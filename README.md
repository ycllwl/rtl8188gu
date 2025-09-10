
Driver for Linux RTL8188GU (RTL8710B) (VID:PID = 0x0BDA:0xB711)
===============================================================

Is not original driver from Realtek, is build from source code from others official Realtek drivers.

Compiling & Building
--------------------
第一步：确定内核头文件已安装

ls -l /usr/src/linux-headers-$(uname -r)


第二步：安装或更新binutils，来自其他教程:
sudo apt-get install binutils

第三步：安装gcc开发环境，来自其他教程:
sudo apt-get install build-essential


拉去源代码：
git clone https://github.com/McMCCRU/rtl8188gu.git

cd rtl8188gu


开始编译，根据自己的架构
make ARCH=arm
make ARCH=arm64

开始安装驱动:
sudo make install

查看设备
lsusb


如果被识别为cdrom

需要运行以下命令，安装eject 功能
apt install eject

然后运行
eject /dev/cdrom

使用以下命令查看可用的WiFi网络：
nmcli dev wifi list

连接到WiFi网络
nmcli dev wifi connect YourWiFiName password yourpassword
