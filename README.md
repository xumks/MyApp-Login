# myapp

一个基于 Java 的 Android 示例应用，用于演示账号和密码输入、Activity 页面跳转、Intent 数据传递以及返回上一页的基础流程。

## 功能特性

- 在首页输入用户名和密码。
- 点击“添加”按钮跳转到结果页。
- 通过 `Intent` 将用户名和密码从 `MainActivity` 传递到 `SecondActivity`。
- 在结果页展示传入的用户名和密码。
- 点击“返回”按钮关闭结果页并回到首页。

## 截图

### 输入页面

![输入页面](ScreenShot_2026-06-28_122757_034.png)

### 结果页面

![结果页面](ScreenShot_2026-06-28_122809_565.png)

## 技术栈

- Android Gradle Plugin 8.6.0
- Java 8
- compileSdk 34
- minSdk 24
- targetSdk 34
- AndroidX AppCompat 1.6.1
- Material Components 1.10.0
- AndroidX Activity 1.8.0
- ConstraintLayout 2.1.4

## 项目结构

```text
myapp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/myapp/
│       │   ├── MainActivity.java
│       │   └── SecondActivity.java
│       └── res/
│           ├── layout/
│           │   ├── activity_main.xml
│           │   └── activity_second.xml
│           └── values/
│               └── strings.xml
├── gradle/libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## 核心文件

- `MainActivity.java`：读取用户名和密码输入，并通过 `Intent` 跳转到结果页。
- `SecondActivity.java`：接收 `Intent` 参数，显示用户名和密码，并提供返回按钮。
- `activity_main.xml`：定义用户名、密码输入框和“添加”按钮。
- `activity_second.xml`：定义结果展示文本和“返回”按钮。
- `AndroidManifest.xml`：声明启动页 `MainActivity` 和内部页面 `SecondActivity`。

## 运行方式

### 使用 Android Studio

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle 同步完成。
3. 选择模拟器或真机设备。
4. 点击 Run 运行 `app` 模块。

### 使用命令行构建

在 Windows PowerShell 中执行：

```powershell
.\gradlew.bat assembleDebug
```

构建成功后，Debug APK 通常位于：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 说明

该项目用于 Android 基础学习和演示，当前未配置正式开源许可证。
