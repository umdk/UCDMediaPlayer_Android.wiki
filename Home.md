- 1 [阅读对象](#1)
- 2 [功能特性](#2)
- 3 [开发准备](#3)
    - 3.1 [开发环境配置](#3.1)
    - 3.2 [设备 & 系统](#3.2)
    - 3.3 [混淆说明](#3.3)

<a name="1"></a>
# 1 阅读对象

本文档面向开发人员、测试人员、合作伙伴及对此感兴趣的其他用户，使用该 SDK 需具备基本的 Android 开发能力。

<a name="2"></a>
# 2 功能特性

- 基于 [ijkplayer][1]
- 支持 RTMP、HLS、HTTP-FLV、RTSP 等协议
- 支持直播、点播播放
- 支持软解、硬解切换
- 支持画幅调整
- 支持全屏、非全屏切换
- 支持屏幕亮度调节
- 支持音量调节
- 支持播放进度拖拉操作
- 支持 arm、armv7a、arm64-v8a、x86 等主流芯片体系架构
- 支持 Android 2.3 以上

<a name="3"></a>
# 3 开发准备

<a name="3.1"></a>
## 3.1 开发环境配置

- Android Studio开发工具。官方[下载地址][2]
- 下载 UCDMediaPlayer SDK。

<a name="3.2"></a>
## 3.2 设备 & 系统

- 设备要求：搭载 Android 系统的设备
- 系统要求：Android 2.3+ (API 9+)

<a name="3.3"></a>
## 3.3 混淆说明

为保证正常使用 SDK ，请在 proguard-rules.pro 文件中添加以下代码：

```
-keep class com.ucloud.** { *; } 
-keep class merge.tv.danmaku.ijk.media.player.** { *; }
```


[1]: https://github.com/Bilibili/ijkplayer
[2]: https://developer.android.com/studio/index.html
