# 尊远阁注入器 (ZunYuange Injector)

## 项目简介

尊远阁注入器是一款功能强大的Android APK注入工具，允许用户将自定义插件注入到现有的APK文件中。该应用采用模块化设计，支持插件管理、APK解析、DEX文件注入等功能，为Android应用定制化提供了灵活的解决方案。

项目使用Android原生开发，基于Java语言编写，遵循Android开发最佳实践。核心注入功能基于dexlib2库实现，支持对DEX字节码的解析和修改。应用架构采用单Activity多Fragment模式，配合Navigation组件实现页面导航，同时使用SharedPreferences实现配置的持久化存储。

## 主要功能

### 核心注入功能

尊远阁注入器提供完整的APK注入解决方案，包括APK文件解析、DEX文件分析、目标Activity定位、插件注入、重打包和签名等完整流程。用户可以通过直观的界面选择需要处理的APK文件，系统会自动解析APK结构并列出所有Activity类供用户选择注入目标。

应用支持单个或批量注入多个插件，每个插件可以独立配置参数。注入过程中会生成详细的操作日志，用户可以实时监控注入进度和结果。注入完成后，系统会生成带有标记的新APK文件，用户可以方便地定位和使用。

### 插件管理系统

应用内置完整的插件管理系统，支持从本地导入插件、从插件市场下载插件以及导入默认插件。插件以ZIP包形式发布，包含classes.dex文件和inject.json配置文件。inject.json定义了插件的名称、介绍、入口类、入口方法、参数类型等元数据信息。

插件管理器负责解析插件配置、维护插件列表、记录插件选择状态，并提供插件配置修改功能。当用户修改插件配置时，系统会自动更新inject.json文件，并同步修改DEX文件中的硬编码字符串常量，确保插件行为符合用户配置。

### 激活码生成器

应用提供激活码生成功能，采用自定义字符映射算法对输入文本进行加密或解密。加密算法将字母和数字映射为中文字符或其他字母组合，支持双向加解密操作。这项功能可以用于生成序列号、激活码等应用场景。

### 多语言支持

应用支持中文和英文两种语言，用户可以在设置中切换界面语言。语言设置会持久化保存，下次启动时自动应用用户选择的语言。界面文本、提示信息、对话框等内容均已实现完整的国际化。

### 版本检测功能

应用内置版本检测功能，用户可以在设置页面手动检查更新。系统会通过Gitee API获取最新发布版本，并与当前应用版本进行比较。如果发现新版本，会显示更新提示；如果已是最新版本，会显示相应提示。系统还会记录上一次检测的版本信息和时间，方便用户查看。

版本检测功能支持语义化版本号比较，使用SharedPreferences持久化存储检测记录，通过AsyncTask在后台线程执行网络请求，确保UI流畅性。

## 技术架构

### 注入技术原理

APK注入的核心原理是在不破坏原始APK功能的前提下，将自定义代码植入目标应用。Android应用以APK格式发布，本质上是一个ZIP压缩包，包含DEX字节码文件、资源文件、AndroidManifest.xml等组件。DEX文件是Dalvik Executable格式，存储应用的字节码指令。

注入流程首先解压目标APK到临时目录，然后解析DEX文件定位目标类。修改目标类的生命周期方法（如onCreate），在方法开头插入对插件初始化方法的调用指令。接着将插件的DEX文件复制到临时目录，并创建plugin_config.json配置文件记录插件元数据。最后将修改后的文件重新压缩为APK格式，并进行签名。

### DEX字节码修改

DEX文件修改使用dexlib2库实现，该库提供了对DEX文件结构的完整访问能力。DEX文件由多个Section组成，包括文件头、字符串表、类型表、方法表、类定义等。每个类定义包含类名、父类名、接口列表、字段列表和方法列表。

修改目标类的onCreate方法时，首先获取方法的原始指令列表，然后创建新的INVOKE_STATIC指令引用插件的初始化方法，接着将新指令插入到列表开头，最后创建新的方法实现替换原始实现。这种方式确保插件代码在目标应用启动时最先执行。

### 插件配置同步

当用户修改插件配置时，系统需要同步更新inject.json和DEX文件中的字符串常量。inject.json存储结构化配置数据，修改相对简单。DEX文件中的字符串常量以只读方式存储，需要使用dexlib2遍历所有CONST_STRING指令，查找与旧配置值匹配的字符串，并替换为新值。

同步更新确保插件行为与用户配置一致。例如，如果插件需要访问特定的服务器地址，用户配置修改后，插件代码中硬编码的地址也需要更新。系统通过比较新旧配置值，只更新发生变化的字符串，避免不必要的文件修改。

## 项目结构

```
app/src/main/java/zunyuange/injector/
├── activity/                          # 界面活动类
│   ├── MainActivity.java              # 主活动，管理底部导航和整体布局
│   ├── HomeFragment.java              # 首页，包含激活码生成器
│   ├── InjectFragment.java            # 注入页面，核心功能入口
│   ├── PluginsFragment.java           # 插件管理页面
│   └── SettingsFragment.java          # 设置页面，包含版本检测、语言设置等功能
├── core/                              # 核心功能类
│   ├── ApkInjector.java               # APK注入主类，处理完整注入流程
│   ├── DexInjector.java               # DEX文件注入工具类
│   ├── AutoInjector.java              # 自动注入器，自动化注入流程
│   ├── PluginManager.java             # 插件管理器
│   ├── Plugin.java                    # 插件数据模型
│   └── PluginLoader.java              # 插件加载器
├── adapter/                           # 适配器类
│   └── PluginAdapter.java             # 插件列表适配器
└── InjectorApplication.java           # 应用类
```

## 核心组件详解

### ApkInjector类

ApkInjector是APK注入的核心处理类，负责执行完整的注入流程。该类的主要方法包括injectPluginToApk()，该方法接收原始APK文件、插件列表、目标类名和输出目录作为参数，执行解压缩、DEX解析、插件注入、重打包和签名等操作。

在解压缩阶段，ApkInjector使用ZipInputStream读取APK文件，将所有条目解压到临时目录。临时目录以APK文件名加_temp后缀命名，注入完成后会自动清理。DEX解析阶段会验证DEX文件格式，确保文件完整性。插件注入阶段会将插件的classes.dex文件复制到临时目录，并为每个插件分配唯一的DEX文件名（classes2.dex、classes3.dex等）。

重打包阶段使用ZipOutputStream将临时目录中的所有文件重新压缩为APK格式。签名阶段使用ApkSigner工具对APK进行签名（当前版本使用默认调试密钥）。注入结果通过InjectionResult内部类返回，包含成功状态、消息列表和错误列表。

### DexInjector类

DexInjector是DEX文件注入的工具类，提供DEX文件验证、类列表获取、类存在性检查和代码注入等功能。该类使用dexlib2库解析和修改DEX字节码，支持API级别21及以上版本。

validateDexFile()方法验证DEX文件格式，检查文件魔数（"dex"）、文件头标志和文件大小。getDexClasses()方法解析DEX文件并返回所有类名列表，类名以DEX格式表示（如Lcom/example/Test;）。checkClassExists()方法检查指定类是否存在于DEX文件中，支持精确匹配和模糊匹配。

modifyDexFiles()方法是核心注入方法，接收目标类名、临时目录和插件列表作为参数。该方法遍历临时目录中的所有DEX文件，定位目标类并修改其onCreate方法或其他生命周期方法。修改时会为每个选中的插件生成一条INVOKE_STATIC指令，将插件的初始化调用插入到目标方法的开头。

### PluginManager类

PluginManager是插件管理的核心类，负责插件的加载、导入、删除和配置管理。该类维护一个Plugin对象列表，并提供插件选择状态的持久化存储。

loadPlugins()方法遍历插件目录，解析每个子目录中的inject.json文件，创建Plugin对象并添加到列表中。importPlugin()方法接收ZIP文件作为参数，解压并验证插件结构，确保包含必要的classes.dex和inject.json文件。插件目录名由插件名称决定，不允许包含特殊字符。

saveSelectedPlugins()方法将当前选中的插件名称列表保存到selected_plugins.json文件中，实现选择状态的持久化。loadSelectedPlugins()方法在应用启动时读取该文件，恢复插件的选择状态。savePluginConfig()方法更新插件的inject.json文件，并使用dexlib2库修改DEX文件中的字符串常量，确保配置同步生效。

### InjectFragment类

InjectFragment是注入功能的主要界面类，提供APK选择、Activity解析和注入启动等用户交互功能。该Fragment包含多个UI组件，包括APK路径显示、目标类名输入、日志输出和操作按钮等。

selectApkFile()方法使用ActivityResultLauncher启动系统文件选择器，允许用户选择APK文件。handleApkFileSelected()方法处理文件选择结果，将URI转换为真实路径并创建File对象。parseActivityFromApk()方法在新线程中解析APK文件，提取所有Activity类并显示选择对话框。

startInject()方法执行实际的注入操作，加载选中的插件列表，调用ApkInjector执行注入，并通过Handler将结果更新到UI。该方法会检查APK文件是否存在、目标类名是否为空等前置条件，并在注入完成后显示结果对话框。

## 使用说明

### 基本操作流程

1. **选择目标APK**：点击"选择APK"按钮，在文件选择器中找到并选择需要注入的APK文件。
2. **解析Activity**：点击"解析Activity"按钮，系统会自动解析APK结构，提取所有Activity类并显示选择对话框。
3. **选择注入目标**：从Activity列表中选择需要注入的目标Activity，通常选择主Activity（如MainActivity）。
4. **配置插件**：切换到"插件"页面，选择需要注入的插件。可以从本地导入插件ZIP包，或从插件市场在线下载。
5. **执行注入**：返回"注入"页面，点击"开始注入"按钮执行注入操作。注入过程会在后台线程进行，日志区域显示详细进度。
6. **获取结果**：注入完成后，系统会显示结果对话框，并提示生成的APK文件位置。

### 插件开发规范

开发插件需要遵循规范的文件结构和配置格式。插件以ZIP包形式发布，包含classes.dex文件（插件代码）和inject.json文件（插件元数据）。ZIP文件应包含classes.dex在根目录，inject.json也在根目录。

inject.json格式如下：

```json
{
  "class": "com.example.plugin.PluginEntry",
  "method": "init",
  "collection": "Landroid/content/Context;",
  "type": "V",
  "plugin_detail": {
    "name": "示例插件",
    "introduction": "这是一个示例插件"
  },
  "plugin_config": {
    "server": "https://example.com",
    "key": "default_key"
  }
}
```

class字段指定插件入口类的全限定名，method字段指定入口方法名，collection字段指定方法参数类型，type字段指定方法返回类型。plugin_detail包含插件的名称和介绍信息，plugin_config定义可配置的参数项。

### 常见问题解决

**APK文件不存在错误**：确保选择的APK文件路径有效且文件未被移动或删除。对于Android 11及以上版本，建议使用应用专属目录存储APK文件。

**权限不足错误**：检查应用是否已获取存储权限。对于Android 11及以上版本，需要在设置页面手动授权"所有文件访问权限"。

**目标类不存在错误**：确认输入的类名完整且正确，包括包名。类名应以字母开头，使用点号分隔包名部分，如com.example.app.MainActivity。

**DEX解析失败错误**：APK可能经过加固或混淆处理，部分DEX修改技术无法处理此类文件。尝试使用未加固的APK进行注入。

## 构建配置

### Gradle配置

项目使用Gradle 8.13构建系统，Android Gradle Plugin版本为8.3.2。最低支持Android 5.0（API级别21），目标Android 14（API级别34）。应用签名使用调试密钥，生产环境应配置正式签名密钥。

主要依赖包括androidx核心库（appcompat、core-ktx、fragment）、Material Design组件（material）、Navigation组件（navigation-fragment、navigation-ui）、Gson JSON库、apksig签名库和dexlib2 DEX处理库。

### 权限配置

应用声明了必要的运行时权限，包括INTERNET（网络访问）、READ_EXTERNAL_STORAGE（读取外部存储）、WRITE_EXTERNAL_STORAGE（写入外部存储）和MANAGE_EXTERNAL_STORAGE（管理所有文件访问）。MANAGE_EXTERNAL_STORAGE权限需要通过Settings页面手动授权，适用于Android 11及以上版本。

## 版本信息

- 项目名称：尊远阁注入器 (ZunYuange Injector)
- 应用包名：zunyuange.injector
- 当前版本：1.0.0
- 开发环境：Android Studio
- 构建工具：Gradle 8.13
- 最低支持：Android 5.0 (API 21)
- 目标平台：Android 14 (API 34)
