# 无印原图

一个用来保存小红书和抖音无水印图片、原画视频的 Android 小工具。

没有后端，不收集数据，也不用登录账号。复制分享链接，或者直接在原 App 里点分享都能解析，点保存后直接存进手机系统相册。

## 下载

直接下载仓库里的文件即可使用：

- 安装包：[WuYinYuanTu.apk](https://github.com/velpro462/wuyinyuantu/blob/main/WuYinYuanTu.apk)（打开文件页后点右上角「Download raw file」）
- 源码包：[WuYinYuanTu_Source.zip](https://github.com/velpro462/wuyinyuantu/blob/main/WuYinYuanTu_Source.zip)
- 校验文件：[SHA256SUMS.txt](https://github.com/velpro462/wuyinyuantu/blob/main/SHA256SUMS.txt)

| 项目 | 说明 |
| :--- | :--- |
| 文件大小 | 3,212,791 字节 |
| APK SHA-256 | `B0ADCFB03239A6906BCFF80C0541F1D15ABFFE05C43A42D4B56C51D315D074FB` |
| 系统要求 | Android 8.0 及以上 |
| 应用包名 | `com.atelier.archive` |

## 怎么用

两种方式都可以：

1. 在小红书或抖音复制分享链接（整段带文案的口令不用手动删，App 会自己挑出链接），切回来点横幅就能直接解析。
2. 在小红书或抖音点「分享」→ 选「无印原图」，会直接跳进来开始解析。

保存位置：图片在相册 `Pictures/AtelierArchive/`，视频在 `Movies/AtelierArchive/`。

大部分公开作品不用做任何配置就能直接提取。如果遇到仅好友可见或平台临时风控，可以点右上角「凭证设置」贴一段网页端 Cookie 试试，平时不用管。

## 支持内容与实现

- **小红书**：从页面 SSR 数据提取无水印图集地址（通过文件魔数自动识别 JPG / PNG / WebP / HEIC 真实后缀）和视频无水印原画流。
- **抖音**：跟踪短链跳转，视频自动切换到无水印流地址，图集通过移动端页面提取原图并等待轮播加载稳定。
- **不占本地缓存**：预览图集和封面时只走内存加载，不写本地磁盘缓存，只有手动点击保存时才会把文件下载进相册。

## 编译源码

基于 Kotlin + Jetpack Compose 编写，使用 OkHttp、Coil、Media3 (ExoPlayer) 与 Android WebView / MediaStore API，需要 JDK 17 与 Android SDK（`compileSdk 34`）：

```bash
./gradlew assembleRelease
```

## 说明

仅限个人学习与合法备份使用，作品著作权归原作者及对应平台所有，请勿用于批量搬运或商业用途。遇到作品已删除、私密内容或平台强制登录验证时无法解析属于正常边界。
