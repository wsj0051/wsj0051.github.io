# Termux

Termux 是 Android 上的 Linux 终端环境，不需要 root，文件都在应用沙箱内：

- `$PREFIX` → `/data/data/com.termux/files/usr`
- `$HOME` → `/data/data/com.termux/files/home`

> 装 Termux 只认 **F-Droid** 或 **GitHub Releases**。Google Play 上的版本已弃用，装出来会有兼容性问题。

## 常用命令速查

| 用途 | 命令 |
| --- | --- |
| 换镜像源 | `termux-change-repo` |
| 装/升包 | `pkg update && pkg upgrade` |
| 访问手机存储 | `termux-setup-storage` |
| 起 sshd | `sshd`（端口 8022） |
| 看本机 IP | `ifconfig \| grep 'inet '` |
| 电脑连过来 | `ssh -p 8022 192.168.0.243` |
| 传文件 | `scp -P 8022 文件 192.168.0.243:~/` |
| 防休眠 | `termux-wake-lock` |
| 服务管理 | `SVDIR=$PREFIX/var/service sv status sshd` |

## 一、基础环境

### 换镜像源

推荐用官方 TUI，避免手改出错：

```shell
termux-change-repo
```

按空格选择仓库，方向键选镜像，回车确认。

手写版（清华 TUNA，2026 现行路径）：

```shell
sed -i 's@^\(deb.*stable main\)$@#\1\ndeb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-main stable main@' $PREFIX/etc/apt/sources.list
apt update && apt upgrade
```

已启用社区源的话，对应的两行：

```shell
# 启用 x11 源时
sed -i 's@^\(deb.*x11 main\)$@#\1\ndeb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-x11 x11 main @' $PREFIX/etc/apt/sources.list.d/x11.list

# 启用 root 源时
sed -i 's@^\(deb.*root main\)$@#\1\ndeb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-root root main @' $PREFIX/etc/apt/sources.list.d/root.list
```

> 老教程里的 `termux-packages-24` / `game-packages-24` 路径已经失效，照抄会 404。改源请用 Termux 内的 `vim`/`nano`，别用带 root 权限的文件管理器。

### 升级与常用工具

```shell
pkg update && pkg upgrade
pkg install vim curl wget git unzip unrar tar openssh
```

> 别写成 `pkg update & pkg upgrade`——`&` 是丢到后台，两个包管理器并行跑会把锁抢坏。

### 访问手机存储

```shell
termux-setup-storage
```

弹窗点「允许」后生成 `~/storage/` 软链：

| 软链 | 实际路径 |
| --- | --- |
| `~/storage/shared` | `/storage/emulated/0` |
| `~/storage/downloads` | `/storage/emulated/0/Download` |
| `~/storage/dcim` | `/storage/emulated/0/DCIM` |

自建快捷方式：

```shell
ln -s ~/storage/shared/wsj0051 ~/wsj0051
```

用 `~/storage/shared/...` 而不是写死 `/storage/emulated/0/...`，个别 ROM 上后者的属主是 `media_rw`，读写权限会莫名失败。

### 快捷键、配色、字体

自定义底部快捷键：

```shell
mkdir -p $HOME/.termux
cat >> $HOME/.termux/termux.properties <<'EOF'
extra-keys = [ \
    ['ESC','<','>','BACKSLASH','=','^','$','()','{}','[]','ENTER'], \
    ['TAB','&',';','/','~','%','*','HOME','UP','END','PGUP'], \
    ['CTRL','FN','ALT','|','-','+','QUOTE','LEFT','DOWN','RIGHT','PGDN'] \
]
EOF
```

改完 `termux-reload-settings` 生效。

配色/字体（ohmyzsh 脚本会一并装好）：

```shell
sh -c "$(curl -fsSL https://github.com/Cabbagec/termux-ohmyzsh/raw/master/install.sh)"
```

之后 `chcolor` 换配色、`chfont` 换字体，也可直接执行 `~/.termux/colors.sh`、`~/.termux/fonts.sh`。

### zsh 自动补全提示

```shell
git clone https://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions
```

`~/.zshrc` 里：

```shell
plugins=(git zsh-autosuggestions)
```

## 二、SSH 远程连接

### 1. 服务端

```shell
pkg install openssh
sshd                  # 启动
pkill sshd            # 停止（当前 ssh 会话也会一起断）
```

- 端口固定 **8022**：Android 不允许普通应用绑定 22，除非有 root
- 配置文件：`$PREFIX/etc/ssh/sshd_config`
- 密码登录：`passwd` 设置/修改（Termux 的密码只用于 ssh，不是锁屏密码）
- 看本机地址：

```shell
ifconfig | grep 'inet '
/system/bin/ip -4 addr show     # Termux 里一般没有 ip 命令，得用绝对路径
```

### 2. 公钥免密（推荐）

在电脑上：

```shell
ssh-keygen -t ed25519 -C "laptop"     # 已有密钥可跳过
ssh-copy-id -p 8022 192.168.0.243
```

手工等价（在**手机**上执行）：

```shell
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAAC3Nza... laptop' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

三个必须记住的点：

1. 文件在 `~/.ssh/authorized_keys`，**不是** home 根目录
2. 必须用 `>>` 追加。写成 `cat id_rsa.pub > authorized_keys` 会把原有公钥全部清掉
3. 权限必须 700 / 600，权限过宽 sshd 会直接拒绝认证

### 3. 用户名其实不重要

Termux 的 sshd 是**单用户模型**：认证通过后一律落到同一个 app uid（`u0_a99`、`u0_a337` 之类），**不校验你请求的用户名**。

```shell
ssh -p 8022 192.168.0.243            # 不写用户名
ssh -p 8022 anything@192.168.0.243   # 写什么都进同一个 shell
ssh -p 8022 u0_a337@192.168.0.243    # 这个才是真实 uid
```

所以别名或脚本里写用户名不是必须的，**端口 + 地址**才是关键。

### 4. 客户端命令

```shell
ssh  -p 8022 192.168.0.243
scp  -P 8022 ./file 192.168.0.243:/data/data/com.termux/files/home/
scp  -P 8022 192.168.0.243:/data/data/com.termux/files/home/file ./
sftp -P 8022 192.168.0.243
```

- `-p` 必须放在目标主机**前面**。写成 `ssh 192.168.0.243 -p 8022` 时，`-p 8022` 会被当成"要在远端执行的命令"
- `scp` 的端口参数是**大写** `-P`，和 ssh 的 `-p` 不一样

### 5. `~/.ssh/config` 别名

```sshconfig
Host termux
    HostName 192.168.0.243
    Port 8022
    User u0_a337
    IdentityFile ~/.ssh/id_ed25519
    PreferredAuthentications publickey
    StrictHostKeyChecking accept-new
```

之后 `ssh termux`、`scp file termux:~/` 都能用。

> 坑：`Host termux 192.168.0.243` 是一行定义**两个**主机名。想废掉别名时，要么只删掉 `termux` 保留 IP 段，要么整段删掉；只删前半句会留下一个没有名字的孤儿块。

### 6. 地址会变，别名别写死

同一台手机在不同网络下地址完全不同：

| 场景 | 典型地址 |
| --- | --- |
| 随身 Wi-Fi 自身做热点 | `192.168.0.1`（就是网关） |
| 手机连随身 Wi-Fi | `192.168.0.243` 这类 |
| 家里局域网 | `192.168.77.x` |

换网段后 `ssh termux` 直接超时，这不是密钥问题，是地址过期了。做法：

- 路由器里给手机做 **DHCP 地址保留**（最省事）
- 或者客户端保留多个 Host 段：`termux-hotspot` / `termux-home`，各自写死地址
- 连之前先在手机上 `ifconfig | grep 'inet '` 核对；装了 VPN / tailscale 时还会多一个 `tailscale0` 地址可用

### 7. 连不上怎么查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `Connection refused` | sshd 没起 / 端口不对 | `pgrep -a sshd`；`sshd` 或 `sv up sshd` |
| `Connection timed out` | IP 变了 / 不在同一网段 / 手机休眠 | 先 ping 网关，再在手机侧 `ifconfig` 核对 |
| `Host key verification failed` | 对端换过 host key，known_hosts 有旧记录 | `ssh-keygen -R "[192.168.0.243]:8022"` 后重连 |
| `Permission denied (publickey)` | 公钥没写进 authorized_keys，或权限不对 | 检查文件内容与 `chmod 600` |
| `Could not resolve hostname termux` | 别名被删了 | 用 `ssh -p 8022 192.168.0.243` 直连 |
| 连上过一会儿就断 | 电池优化 / Doze 冻结了 Termux | `termux-wake-lock` + 电池设为「不受限制」 |

### 8. 安全

- 如果只用公钥，`$PREFIX/etc/ssh/sshd_config` 里加 `PasswordAuthentication no`
- `authorized_keys` 只放自己的公钥，换设备顺手删旧的
- 不要把 8022 映射到公网；要远程访问就走内网穿透并加认证

## 三、后台常驻与定时任务

### 保活三件套

1. `termux-wake-lock`——每次 Termux 启动都要重新拉，建议写进 `.bashrc`
2. 系统设置 → 应用 → Termux → 电池 → **不受限制**
3. 可选 **Termux:Boot**：`~/.termux/boot/*.sh` 开机自动执行。不装的话，重启后必须**手动打开一次 Termux** 才会恢复服务

### runit 托管服务（termux-services）

```shell
pkg install termux-services

export SVDIR=$PREFIX/var/service    # 脚本里显式设置，否则 sv 找不到服务目录
sv status sshd crond
sv up sshd                          # 启动 + 守护（挂了自动拉起）
sv down sshd                        # 停止
```

- 服务目录里出现 `down` 文件 = 该服务被禁用，`sv up` 也不会拉起；删掉 `down` 再 `sv up`
- `sv status` 报 `unable to change to service directory` 基本都是没设 `SVDIR`

### cron（cronie）

```shell
pkg install cronie
crond -n -s           # 前台跑；交给 runit 就用 sv up crond
crontab -l            # 查看
crontab -e            # 编辑
```

五个高频坑：

1. **PATH 很短**：cron 里的 `PATH` 可能只有 `$PREFIX/bin`，命令统一写绝对路径
2. **`$HOME` 可能为空**：`~` / `$HOME` 不一定展开，脚本里写死 `/data/data/com.termux/files/home/...`
3. **重定向写错**：`>> ~/app.log 2>&1` 多打一个 `>` 会生成 `~/app.log>`，任务看起来"没执行"，日志进了别的文件
4. **crond 不常驻**：只在 `.bashrc` 里 `crond &` 的话，重启或被系统回收后静默消失，所有定时任务集体失效
5. **锁屏 Doze 漏跑**：睡眠期间任务会被跳过，需要 wake lock + 补跑机制

### 漏跑排查四步

```shell
pgrep -a crond; sv status crond                 # 1. 进程还在不在
crontab -l | cat -A                             # 2. 有没有隐藏字符 / 重定向写错
ls -l ~/logs/ ~/.local/share/<app>/logs/        # 3. 当天有没有新日志
uptime; ps -o pid,etime,args -p <pid>           # 4. 设备刚重启？进程才活了几分钟？
```

第 4 步最有用：设备 `up 3:28` 而 crond 只跑了 18 分钟，就说明它是重启后被手动拉起来的，中间那几个时段全部漏掉。

### 会话打开即补跑（没有 Termux:Boot 的替代方案）

思路：每个时段跑完写一个标记文件；打开 Termux 时检查"今天该跑的时段有没有标记"，缺的就在后台补跑。

`~/.bashrc` 末尾：

```shell
[ -x "$HOME/bin/catchup.sh" ] && bash "$HOME/bin/catchup.sh" >/dev/null 2>&1 &
```

`~/bin/catchup.sh` 骨架：

```bash
#!/data/data/com.termux/files/usr/bin/bash
H=/data/data/com.termux/files/home
D="$H/.state"; mkdir -p "$D" "$H/logs"
NOW=$(date +%H%M); TODAY=$(date +%Y%m%d)

# 判断：到点且今天还没跑过，才算欠账
due=()
want() { [ "$NOW" -ge "$2" ] || return 0
         [ -f "$D/.done-$TODAY-$1" ] || due+=("$1"); }
want morning 0900
want evening 2000

[ ${#due[@]} -eq 0 ] && exit 0
( for s in "${due[@]}"; do
    bash "$H/bin/job.sh" "$s"
    touch "$D/.done-$TODAY-$s"
  done ) >/dev/null 2>&1 &
```

`~/bin/job.sh` 里用 `flock` 保证同一时刻只有一个人在跑（cron 和补跑不会撞车）：

```bash
exec 9>"$D/.job.lock"
flock -n 9 || { echo "已有任务在跑，跳过"; exit 0; }
```

### 日志切割

```bash
[ -s "$LOG" ] && [ "$(stat -c %s "$LOG")" -gt 2097152 ] \
  && mv "$LOG" "$LOG.$(date +%Y%m%d-%H%M%S)"
```

单文件超 2MB 就切一份带日期的，避免日志无限涨。

## 四、开发环境

### Node / nvm

```shell
pkg install nodejs
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

nvm 会把 `$PREFIX` 当成全局前缀而拒绝执行，切换版本前临时 `unset PREFIX`，用完还原。

### Python

```shell
pkg install python
```

临时起个文件服务器，比装 `http-server` 省事：

```shell
python -m http.server 8080
```

### Rust（编译产物可直接给同架构设备用）

```shell
pkg install rust
cd repo && cargo build --release
```

Termux 编出来的 aarch64 二进制可以直接 `scp` 到另一台 Termux 运行：我在备用手机上编译，推给随身 Wi-Fi 那台的 `$PREFIX/bin/` 覆盖旧版本（替换前先 `cp` 一份带日期的备份）。

增量编译很快（无改动 1 秒内），换依赖库那种全量重编在手机上大概 5 分钟。

### Java（仅存档）

```shell
pkg install ecj termux-tools dx
ecj Hello.java
dx --dex --output=Hello.dex Hello.class
dalvikvm -cp Hello.dex Hello
```

一键脚本 `ecj.sh`：

```bash
#!/usr/bin/sh
ecj "$1.java"
dx --dex --output="$1.dex" "$1.class"
dalvikvm -cp "$1.dex" "$1"
```

> `dx` 在新版 Android 构建工具链里已被 `d8` 取代，这套只当历史记录，新项目用 Gradle。

### 简易 Linux 容器（谨慎）

```shell
echo "deb [trusted=yes] https://yadominjinta.github.io/files/ termux extras" >> $PREFIX/etc/apt/sources.list
pkg in atilo-cn
atilo pull debian
atilo run debian
```

tmoe：

```shell
. <(curl -L gitee.com/mo2/linux/raw/2/2)
```

> 这类脚本仓库更新不稳定，执行前先看一遍内容；装完 Java/Tomcat 的目录对应
> `/data/data/com.termux/files/home/.atilo/debian/usr/local/java`，`/etc/profile` 里配 `JAVA_HOME` 即可。

## 五、备份与同步

### 手工 tar 备份

```shell
cd /data/data/com.termux/files
tar -zcf ~/storage/shared/termux-backup-$(date +%Y%m%d).tar.gz home usr
```

要点：

- 必须在 `files` 目录下打包，包内路径才是 `home/`、`usr/` 这种相对路径
- 备份前最好 `sv down` 掉常驻服务，避免备份到写了一半的文件

### 恢复

别直接 `rm -rf home usr`——解压失败就彻底没有退路了。稳妥顺序：

```shell
cd /data/data/com.termux/files
mv home home.bak.$(date +%Y%m%d-%H%M%S)
tar -zxvf ~/storage/shared/termux-backup-20261124.tar.gz -C /data/data/com.termux/files
```

覆盖 `usr/` 相当于换掉整套二进制，解压完**重启 Termux** 再验证；出问题把 `home.bak.*` 改回去即可。

### rsync 同步

```shell
rsync -avz -e "ssh -p 8022" ./notes/ 192.168.0.243:~/notes/
```

## 六、杂项

### 通知栏时间显示秒

需要 shell 权限（`adb shell` 或 root 后的 `tsu`）：

```shell
pkg install tsu
tsu
settings put secure clock_seconds 1
```

普通 Termux 会话直接执行会报权限不足。

### 启动问候语 / neofetch

```shell
vim $PREFIX/etc/motd
```

想让 motd 执行脚本：写个 `motd.sh`，然后

```shell
mv $PREFIX/etc/motd $PREFIX/etc/profile.d/motd.sh
```

出现"触发两次"时，改成只从 shell 配置里调用：

```shell
mv $PREFIX/etc/profile.d/motd.sh ~/motd.sh
echo "$PREFIX/bin/bash ~/motd.sh" >> ~/.zshrc
```

neofetch 显示内容改 `~/.config/neofetch/config.conf`，`ascii_distro="linux"` 可把安卓图标换成 Linux。

## 参考链接

1. [国光 - Termux](https://www.sqlsec.com/2018/05/termux.html)
2. [清华 TUNA Termux 镜像帮助](https://mirror.tuna.tsinghua.edu.cn/help/termux/)
3. [Termux Wiki](https://wiki.termux.com/wiki/Main_Page)
4. [tmoe-linux](https://github.com/2moe/tmoe-linux)
