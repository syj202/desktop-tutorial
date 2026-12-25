# 月薪猫散味舞 Arduino Uno 项目




1.   月薪喵 · 散味舞（28 帧流畅版）

2.   适配：Arduino UNO / Nano + 0.96 寸 128x64 SSD1306 I2C OLED

3. 

4.   相比上一版：

5.     原版 14 帧、每帧 120ms；本版改成 28 帧、每帧 60ms。

6.     循环总时长不变（约 1.68 秒），但帧数翻倍，动作更流畅。

7. 

8.   不需要安装 Adafruit 库，只用 Arduino 自带的 Wire 库。

9.   接线：VCC -> 5V（或模块标注的 3.3V）、GND -> GND、SDA -> A4、SCL -> A5。

10.   如果屏幕不亮：把 OLED_ADDR 从 0x3C 改成 0x3D 再试。


