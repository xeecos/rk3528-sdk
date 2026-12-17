# 11 · Windows / WSL2 搭建 W132D 开发环境（本机实录）

本文记录在一台 **Windows + WSL2 Ubuntu 22.04** 机器上把路线 D（ZTE W132D 主线 Linux）
环境从零配到可构建的完整步骤与踩过的坑。通用 WSL2 说明见 [09-WSL2构建指南.md](09-WSL2构建指南.md)，
W132D 路线本身见 [10-W132D主线Linux.md](10-W132D主线Linux.md)。

## 1. 本机基线

| 项 | 状态 |
|---|---|
| WSL | `Ubuntu-22.04`，VERSION=2，`systemd=true`（已启用），普通用户 `<用户名>` |
| 资源 | 宿主机 32 线程 / 32 GiB 内存；WSL2 内 15 GiB 内存、32 线程 |
| WSL 磁盘 | ext4.vhdx 位于 C 盘，虚拟盘 1007 GiB，可用约 880 GiB（thin 增长，注意 C 盘物理余量） |
| 系统 Python | 3.10.12（Ubuntu 22.04 自带，**不能**替换 `/usr/bin/python3`） |
| Docker | 未装 Docker Desktop，改为 WSL 内原生 Docker Engine 29.1.3 + buildx 0.30.1 |
| 网络 | GitHub / ghcr.io 直连约 15 KB/s；宿主机 Clash(7890) 可用时明显加速，但单流到 ghcr CDN 仍只有 ~80 KB/s |

## 2. 一次性配置步骤

以下命令除特别说明外均在 WSL2 的 Ubuntu 里执行；需要 root 的步骤在 Windows 侧用
`wsl.exe -d Ubuntu-22.04 -u root -- ...` 执行（由 root 直接运行，无需普通用户提权）。

### 2.1 仓库检出换行符（必须先做）

Windows 上 `core.autocrlf=true` 会把脚本检出成 CRLF，WSL 下直接报
`/usr/bin/env: 'bash\r': No such file or directory`。

- 仓库已添加 `.gitattributes`（`* text=auto eol=lf`），新克隆自动为 LF；
- 已有检出执行一次：

```bash
git config --local core.autocrlf false
# 删除已跟踪文件后重新检出（工作区无改动时）
git ls-files | while IFS= read -r f; do rm -f -- "$f"; done && git checkout -- .
```

### 2.2 编译依赖与 Python 3.12

```powershell
# 管理员/root：基础依赖 + deadsnakes PPA + Docker
wsl -d Ubuntu-22.04 -u root
add-apt-repository -y ppa:deadsnakes/ppa
apt-get update
apt-get install -y --no-install-recommends \
  build-essential git curl wget unzip zip rsync sudo file cpio \
  device-tree-compiler gdisk parted lz4 u-boot-tools \
  libncurses-dev libssl-dev libelf-dev zlib1g-dev flex bison gawk \
  python3 python3-setuptools python3.12 python3.12-venv python3.12-dev \
  docker.io docker-buildx qemu-user-static binfmt-support
```

Ubuntu 22.04 的系统 `python3` 是 3.10，而 W132D 构建要求 **3.12+**。不要动 `/usr/bin/python3`，
而是做一个只对当前普通用户生效的软链接目录，并在 `config/sdk.local.conf` 里把它放到 PATH 最前：

```bash
mkdir -p ~/rk3528-work/bin
ln -sf /usr/bin/python3.12 ~/rk3528-work/bin/python3
```

### 2.3 Docker：镜像加速 + 透明代理

国内直连 Docker Hub 超时、ghcr.io 极慢，需要两层配置：

1. `/etc/docker/daemon.json` 配 `registry-mirrors`（`docker.m.daocloud.io`、`docker.1ms.run`、
   `docker.xuanyuan.me`、`docker.1panel.live`），解决 Docker Hub 拉取；
2. ghcr.io 不走 mirror，需要给 dockerd 配代理。WSL2 NAT 模式下 Windows 主机就是默认网关，
   用包装脚本动态探测网关和 7890 端口（Clash 没开时自动退回直连），systemd drop-in 替换
   `ExecStart`（脚本为 `/usr/local/bin/dockerd-with-proxy.sh`，drop-in 为
   `/etc/systemd/system/docker.service.d/override.conf`），`daemon-reload` 后重启 docker：

```bash
# 关键逻辑（完整脚本见 /usr/local/bin/dockerd-with-proxy.sh）
GW="$(ip route | awk '/^default/{print $3; exit}')"
if timeout 1 bash -c "exec 3<>/dev/tcp/$GW/7890" 2>/dev/null; then
  export HTTP_PROXY="http://$GW:7890" HTTPS_PROXY="http://$GW:7890"
  export NO_PROXY="localhost,127.0.0.1,::1,docker.m.daocloud.io,docker.1ms.run,docker.xuanyuan.me,docker.1panel.live"
fi
exec /usr/bin/dockerd "$@"
```

```powershell
wsl -d Ubuntu-22.04 -u root -- systemctl enable --now docker
wsl -d Ubuntu-22.04 -u root -- usermod -aG docker <用户名>
```

### 2.4 Git 走 Clash + 改 HTTP/1.1

宿主机 Clash 自启时用 `export https_proxy=http://<网关>:7890` 加速 GitHub；实测经代理大包传输
偶发 `GnuTLS recv error`，改用 `git config --global http.version HTTP/1.1` 后稳定。
本仓库 `config/sdk.local.conf` 已内置：探测到网关 7890 可用时自动导出 `http_proxy/https_proxy`，
未运行 Clash 则直连，无需手工切换。

### 2.5 本机配置文件 `config/sdk.local.conf`

以 `config/sdk.wsl.conf.example` 为模板（已被 `.gitignore` 忽略），要点：

- `RK_WORKSPACE` / `RK_DOWNLOAD_DIR` / `RK_OUTPUT_DIR` / `RK_LOG_DIR` 全部指向
  `~/rk3528-work/*`（WSL2 原生 ext4，不能是 `/mnt/d`）；
- `PATH="$HOME/rk3528-work/bin:$PATH"` 让 `python3` 解析到 3.12；
- `RK_JOBS=16`；
- 自动探测 Clash 7890 并导出 `http_proxy/https_proxy`。

## 3. 验收记录

```bash
cd /mnt/d/Projects/rk3528-sdk
./rk3528-sdk.sh config                  # 4 个目录均在 ~/rk3528-work 下
./rk3528-sdk.sh check-host              # 必需命令全部 [OK]，工具链警告只影响路线 A/B/C
./rk3528-sdk.sh w132d init              # 克隆上游到 ~/rk3528-work/workspace/w132d-linux-mainline
./rk3528-sdk.sh w132d fetch --download  # 生成 out/manifest.json 并下载 159 MiB 锁定输入
./rk3528-sdk.sh w132d verify static     # Static and English-language checks passed
./rk3528-sdk.sh w132d build flash-tools # 产出 out/flash-tools/linux-amd64/rkdeveloptool
./rk3528-sdk.sh w132d status            # Python 3.12 / docker / dtc / sgdisk / fdisk / loop 全部 [ OK ]
```

`w132d build kernel` 首次运行会自动：

1. 拉取 `ghcr.io/armbian/docker-armbian-build:armbian-debian-trixie-latest`（6.35 GB）并派生
   `armbian.local.only/armbian-build` 镜像；
2. 用 `oras` 从 `ghcr.io/armbian/shallow/kernel-git:latest` 下载 **4.0 GB** 的
   `linux-complete.git.tar`（上游硬编码 `KERNEL_GIT=full`）；
3. 之后才是内核编译。

本机实测到第 2 步（`Getting ORAS manifest`）即止：经 Clash 单流约 80 KB/s，且偶发
`stream error: PROTOCOL_ERROR`，4 GB 需数小时。**环境本身无问题**，换更快的代理节点/网络后重跑
同一条 `./rk3528-sdk.sh w132d build kernel` 即可，Docker 镜像和已下载的 `cache/` 会复用。

## 4. 遗留注意事项

- **C 盘空间**：`ext4.vhdx` 在 C 盘且只增不减。当前 WSL 已用约 81 GiB，Docker 镜像另占 6 GiB+；
  完整镜像构建至少还要 35 GiB。C 盘余量不足时先 `wsl --shutdown` 压缩 vhdx 或迁移发行版。
- **USB 刷写**：WSL2 未启用 `CONFIG_USB_STORAGE`，`w132d flash` 仅能在 WSL 里做下载、校验与
  dry-run；真正刷写按 [10-W132D主线Linux.md](10-W132D主线Linux.md) 第 6 节，用原生 Ubuntu 或
  刷写包内的 Windows 脚本（上游标注实机兼容性待确认）。
- **不要改动系统 `/usr/bin/python3`**：3.12 只通过 `~/rk3528-work/bin/python3` 软链接对
  本仓库脚本生效。
