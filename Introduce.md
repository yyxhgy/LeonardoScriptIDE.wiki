## LeonardoScriptIDE
### 前言
arduino leonardo这块板子应该也有不少人知道吧，对，就在前几天，我终于遇上了它。先说说它的两个优点：
1. 价格便宜，性价比极高。
2. 即插即用，能够从硬件层模拟键盘鼠标，还支持串口通信！在win10系统上感觉都不用安装驱动！

实在是太惊喜了，苦苦寻找的这样一种硬件终于到手了。

### 目标
现在这个项目是用C#为基础语言开发，后期可能会加入Lua脚本，用于一些复杂、可变的逻辑的编写。以下是我最初想起要做这个项目的几个目标点：
1. LeonardoScriptIDE作为主程序能与Leonardo开发板通过串口进行通信并控制Leonardo输出键鼠信号，可以理解成大脑和双手的关系。
2. LeonardoScriptIDE可以识别Game的画面，捕捉Game characters，可以在画面上指定多个功能区，并定义这些功能区域，LeonardoScriptIDE能够了解这些区域的规则，并能对这些区域的变化做出反应（这一点需要引入深度学习，LeonardoScriptIDE实现自主学习）。
3. LeonardoScriptIDE实现极简的图形化配置。