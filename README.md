# 实验一：Hello World 应用开发

姓名：张博凯 
班级：软工2班 
学号：121052023047

## 一、实验目的

1. 熟悉 Android Studio 开发环境的基本操作
2. 掌握 Android 应用的基本项目结构
3. 理解 XML 布局文件与 Java 代码的关联方式
4. 学会构建并运行简单的 Android 应用

## 二、实验环境

- 操作系统：Windows 10/11
- 开发工具：Android Studio Giraffe | 2022.3.1
- 模拟器：Pixel 6 API 33
- JDK 版本：17.0.6

## 三、实验内容与步骤

### 1. 创建新项目

- 打开 Android Studio，选择 "New Project"
- 选择 "Empty Activity" 模板，点击 "Next"
- 配置项目信息：
  - 项目名称：MyApplication
  - 包名：com.example.myapplication
  - 保存位置：自定义路径
  - 语言：Java
  - 最低 SDK：API 24 (Android 7.0)
- 点击 "Finish" 完成项目创建

### 2. 分析项目结构

主要文件及目录说明：

- `app/src/main/java/com/example/myapplication/MainActivity.java`：主活动类，应用的入口点
- `app/src/main/res/layout/activity_main.xml`：主布局文件，定义界面元素
- `app/src/main/AndroidManifest.xml`：应用清单文件，声明组件和权限

### 3. 布局文件设计（activity_main.xml）

使用 ConstraintLayout 作为根布局，添加一个 TextView 显示 "Hello World!" 文本，关键代码如下：

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

- 通过约束属性（`layout_constraintXXX`）将 TextView 居中显示在父布局中
- `match_parent` 表示宽高与父布局一致
- `wrap_content` 表示宽高适应内容大小

### 4. 主活动代码实现（MainActivity.java）

实现应用启动逻辑，设置布局文件并处理系统窗口 Insets，关键代码如下：

```java
package com.example.myapplication;

import android.os.Bundle;
import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // 启用边缘到边缘显示模式
        EdgeToEdge.enable(this);
        // 设置布局文件
        setContentView(R.layout.activity_main);
        // 处理系统窗口Insets，避免内容被状态栏/导航栏遮挡
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });
    }
}
```

- `onCreate()` 方法是活动创建时的回调，用于初始化操作
- `setContentView(R.layout.activity_main)` 关联布局文件与活动
- `EdgeToEdge.enable(this)` 启用沉浸式布局模式

### 5. 运行应用

- 连接模拟器或真实设备

- 点击 Android Studio 工具栏中的 "Run" 按钮

- 等待应用编译、安装并启动

  截图展示：

  ![Snipaste_2025-10-21_15-17-57](README.assets/Snipaste_2025-10-21_15-17-57.png)

## 四、实验结果

应用成功运行后，模拟器屏幕中央显示 "Hello World!" 文本，界面适配系统状态栏和导航栏，无内容被遮挡现象。运行效果如下：

（此处可插入应用运行截图）

- 截图说明：屏幕中央显示黑色 "Hello World!" 文本，背景为白色，顶部适配状态栏，底部适配导航栏

## 五、实验总结

1. 本次实验成功创建了第一个 Android 应用，理解了 Android 项目的基本结构
2. 掌握了 XML 布局文件的编写方法，学会使用 ConstraintLayout 进行界面布局
3. 理解了 Activity 作为应用入口的作用，以及 `onCreate()` 方法的初始化逻辑
4. 了解了 Android 10 及以上的边缘到边缘（EdgeToEdge）显示模式的实现方式
5. 遇到的问题及解决：初始运行时文本被状态栏遮挡，通过设置 WindowInsets 监听解决了该问题

## 六、思考题

1. 如何修改 "Hello World!" 文本的颜色和大小？
   - 答：在 TextView 中添加 `android:textColor="#FF0000"`（设置红色）和 `android:textSize="24sp"`（设置大小）属性
2. 布局文件中的 `tools:context` 属性有什么作用？
   - 答：用于指定该布局文件默认关联的 Activity，便于 Android Studio 提供上下文相关的提示和预览
