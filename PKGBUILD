# 国信证券金太阳智能版 (Xtg), 从官方 deb 重打包
# 官方已下架 deb, 存档在 github: tdxf1/guosen-xtg (自维护)

pkgname=guosen-xtg
_debver=1.0.1.00768
pkgver=1.0.1.00768
pkgrel=1
pkgdesc='国信证券金太阳智能版客户端 (Guosen Xtg stock trading client for Linux)'
arch=('x86_64')
url='https://www.guosen.com.cn'
license=('custom')
# 自带 Qt 5.14.2 + ICU 56 (RUNPATH $ORIGIN), 只需底层系统库
depends=('dbus' 'fontconfig' 'freetype2' 'gcc-libs' 'glib2' 'krb5' 'libdrm'
         'libglvnd' 'libx11' 'libxcb' 'libxcomposite' 'libxext'
         'libxkbcommon-x11' 'wayland' 'zlib')
# 自带 Qt5Network 运行时 dlopen libssl (实测含 "Incompatible version of
# OpenSSL" 加载逻辑), 系统 openssl 3 不被 Qt 5.14 支持
optdepends=('openssl-1.1: 程序内嵌网页/公告 HTTPS 加载失败时尝试')
options=('!strip')
# 别让 makepkg 把 .deb 当 ar 自动解开, 解包在 package() 里显式做
noextract=("com.guosen.xtg_${_debver}_amd64-c5e27907.deb")
_commit='5cbb276d9ea8672867cde3afcfed83536a69ff48'
source=("https://raw.githubusercontent.com/tdxf1/guosen-xtg/${_commit}/com.guosen.xtg_${_debver}_amd64-c5e27907.deb")
sha256sums=('a6f11140421d730eae01d46948f89d6117569b603e3fc378821ed4e3c43c2bc1')

package() {
    # deb 的 data.tar.xz 即最终布局: opt/apps/com.guosen.xtg/{files,entries}
    ar p "${srcdir}/com.guosen.xtg_${_debver}_amd64-c5e27907.deb" data.tar.xz \
        | bsdtar -xJf - -C "${pkgdir}"

    local _appdir="${pkgdir}/opt/apps/com.guosen.xtg"

    # deb 的 ./opt、./opt/apps 顶层目录带 777 (UOS 打包怪癖), 归一为 755;
    # files/bin/ 保留上游 777 — 程序运行时写回安装目录 (Disk/日志), 755 会存不上配置
    chmod 755 "${pkgdir}/opt" "${pkgdir}/opt/apps"

    # 自带 Qt 5.14 的 wayland 平台插件在 wlroots (Hyprland 等) 下初始化即崩,
    # 强制 xcb 走 XWayland; X11 下无副作用
    sed -i '/^export LD_LIBRARY_PATH=/a export QT_QPA_PLATFORM=xcb' \
        "${_appdir}/files/bin/Xtg_Startup.sh"

    # 桌面入口: Exec/Icon 改用标准注册方式, 不留 /opt 绝对路径
    install -Dm644 "${_appdir}/entries/applications/com.guosen.xtg.desktop" \
        "${pkgdir}/usr/share/applications/com.guosen.xtg.desktop"
    install -Dm644 "${_appdir}/entries/icons/hicolor/scalable/apps/com.guosen.xtg.svg" \
        "${pkgdir}/usr/share/icons/hicolor/scalable/apps/com.guosen.xtg.svg"
    # 类名同名副本: 顶栏/dock 等按 WM_CLASS(app_id) 查主题图标的组件用;
    # 大小写必须与窗口 class "Xtg" 逐字一致 (Qt 主题查找精确匹配)
    install -Dm644 "${_appdir}/entries/icons/hicolor/scalable/apps/com.guosen.xtg.svg" \
        "${pkgdir}/usr/share/icons/hicolor/scalable/apps/Xtg.svg"
    sed -i "s|^Icon=.*|Icon=com.guosen.xtg|" \
        "${pkgdir}/usr/share/applications/com.guosen.xtg.desktop"
    # 窗口类映射: 启动器/标准任务栏借此把窗口 "Xtg" 对回本 .desktop
    sed -i '/^Icon=/a StartupWMClass=Xtg' \
        "${pkgdir}/usr/share/applications/com.guosen.xtg.desktop"
    # Exec 同样走标准注册: /usr/bin/guosen-xtg 软链 (启动脚本有 shebang, 可直接 exec)
    sed -i "s|^Exec=.*|Exec=guosen-xtg|" \
        "${pkgdir}/usr/share/applications/com.guosen.xtg.desktop"

    # 命令行启动器 (Xtg_Startup.sh 内部全是绝对路径, 软链安全)
    install -dm755 "${pkgdir}/usr/bin"
    ln -s /opt/apps/com.guosen.xtg/files/bin/Xtg_Startup.sh \
        "${pkgdir}/usr/bin/guosen-xtg"

    # 第三方许可声明 (Qt/zlib/ICU 等)
    install -Dm644 "${_appdir}/files/bin/SysConfig/license/thirdpartylegalnotices.txt" \
        "${pkgdir}/usr/share/licenses/${pkgname}/thirdpartylegalnotices.txt"
}
