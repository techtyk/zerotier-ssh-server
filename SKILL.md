---
name: zerotier-ssh-server
description: 将当前电脑配置为可通过 ZeroTier 远程 SSH 访问的服务器。当用户想要远程连接这台电脑、设置远程访问、配置 SSH 服务器、安装 ZeroTier、让电脑作为服务器使用、从外部访问本机时触发。也适用于用户提到远程桌面、远程控制、外网访问内网、组网、虚拟局域网、tailscale 替代、穿透、remote access、SSH from outside 等场景。
---

将当前 Linux 电脑配置为可通过 ZeroTier 虚拟网络远程 SSH 登录的服务器。

## 前提条件

- Linux 系统（systemd + GNOME/KDE）
- 有 sudo 权限（从 `~/.env` 的 `SUDO_PASSWORD` 获取）
- 有互联网连接

## 工作流程

### 第一步：环境检查

确认系统环境可以安装：

```bash
cat /etc/os-release | grep -E "^(ID|VERSION_CODENAME|VERSION_ID)="
dpkg --print-architecture
systemctl is-active ssh 2>/dev/null
which zerotier-cli 2>/dev/null
```

记录 `VERSION_CODENAME`（如 `jammy`）和架构（如 `amd64`），后续安装需要用到。

如果 SSH 已运行且 ZeroTier 已安装，跳过对应步骤。

### 第二步：禁止系统休眠

调用 `sleep-control` skill 禁止休眠。远程服务器不能因合盖或空闲而挂起。

如果 sleep-control 不可用，手动执行：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### 第三步：安装 OpenSSH Server

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S apt update
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S apt install -y openssh-server
```

验证：

```bash
systemctl is-active ssh
```

应输出 `active`。

### 第四步：安装 ZeroTier

**优先尝试官方安装脚本**（速度快、自动更新）：

```bash
curl -s https://install.zerotier.com -o /tmp/zerotier-install.sh
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S bash /tmp/zerotier-install.sh
```

如果官方脚本失败（常见原因：APT 源被代理/防火墙拦截，报错 `NOSPLIT` 或 `没有数字签名`），**使用直接下载 deb 包的回退方案**：

1. 查找最新版本：

```bash
curl -sL "https://download.zerotier.com/RELEASES/" | grep -oP 'href="[^"]*"' | sort -V | tail -5
```

2. 找到版本号后（如 `1.16.2`），下载对应系统的包：

```bash
# CODENAME 来自第一步（如 jammy）
curl -L "https://download.zerotier.com/RELEASES/<VERSION>/dist/debian/<CODENAME>/zerotier-one_<VERSION>_amd64.deb" -o /tmp/zerotier-one.deb
```

3. 验证下载成功（不是 HTML 重定向页面）：

```bash
file /tmp/zerotier-one.deb
# 应输出: Debian binary package (format 2.0)...
# 如果输出 ASCII text，说明下载被重定向了，需要检查 URL
```

4. 安装：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S dpkg -i /tmp/zerotier-one.deb
```

验证安装：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli info
# 应输出: 200 info <NODE_ID> <VERSION> ...
```

记录 **节点 ID**（如 `d299bcfd48`），后续需要提供给用户。

### 第五步：加入 ZeroTier 网络

向用户询问 Network ID。用户需要先在 [my.zerotier.com](https://my.zerotier.com) 创建网络。

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli join <NETWORK_ID>
```

检查状态：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli listnetworks
```

### 第六步：排查 IP 分配问题

`listnetworks` 的状态可能有以下情况：

| 状态 | 含义 | 处理 |
|------|------|------|
| `REQUESTING_CONFIGURATION` | 已加入但未拿到 IP | 需要用户在 ZeroTier 后台操作 |
| `OK` + 有 IP | 成功 | 记录 IP，完成 |
| `ACCESS_DENIED` | 未被授权 | 需要用户在后台 Auth |

**如果持续卡在 `REQUESTING_CONFIGURATION`**（这是最常见的问题），引导用户完成以下操作：

1. 在 [my.zerotier.com](https://my.zerotier.com) 的网络管理页面
2. **Members 列表**：找到节点 ID，勾选 **Auth**
3. **IPv4 Auto-Assign**：确保开启了自动分配，或手动给节点分配 IP
4. **Managed Routes**：确保配置了网段（如 `10.67.21.0/24`）

如果用户已授权但仍未拿到 IP，尝试：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S systemctl restart zerotier-one
sleep 5
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli listnetworks
```

或者退出重新加入：

```bash
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli leave <NETWORK_ID>
sleep 2
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli join <NETWORK_ID>
sleep 5
source ~/.env && echo "$SUDO_PASSWORD" | sudo -S zerotier-cli listnetworks
```

注意：重新加入后节点 ID 不变，但可能需要重新授权。

### 第七步：验证并汇报

当 `listnetworks` 显示 `OK` 且有分配的 IP 时，验证网络接口：

```bash
ip addr show | grep -A2 "zt"
```

向用户汇报最终结果，包含以下信息：

```
## 远程连接信息

| 项目 | 值 |
|------|-----|
| ZeroTier IP | <分配的IP> |
| SSH 端口 | 22 |
| 用户名 | <当前系统用户名> |

从远程设备连接：
1. 安装 ZeroTier 并加入网络 <NETWORK_ID>
2. 在 my.zerotier.com 授权该设备
3. ssh <用户名>@<ZeroTier_IP>
```

## 注意事项

- sudo 密码始终通过 `source ~/.env && echo "$SUDO_PASSWORD" | sudo -S` 获取
- ZeroTier 官方 APT 源在企业/校园网络中经常被拦截，直接下载 deb 包是可靠的回退方案
- 下载 deb 时必须用 `file` 命令验证，GitHub 重定向可能只下载到 9 字节的 HTML
- Ubuntu 的 codename 必须与 ZeroTier 发布目录匹配（jammy、noble 等）
- 远程服务器需要休眠禁用，否则合盖或空闲后无法连接
