# openDecabot
The easiest 3D printed robot you can assemble and program using ESP32 C3 Super Mini and MicroPython. Made in Brazil, _Coisado no Ceará_.

**Assembly Instructions on WIKI http://github.com/triwaca/openDecabot/wiki**

![Decabot robot on a Table](images/openDecabot_onTable.jpg)
![A hand holding a Decabot robot](images/openDecabot_onHand.jpg)

## Hardware
### ESP32 C3 microcontroler
![esp32c3](images/esp32c3.jpg)

openDecabot® now uses the ESP32C3 controler, a powerful and small microcontroler. Coupling with it's expansion shield, users can build a robot without soldering or complex assembling componets.

By using the Espressif ESP32 platform, the openDecabot® is nativelly equiped with Wi-Fi and Bluetooth capabilities, allowing great IoT experiences, such as remote control and telemetry.

#### Assembling
![connection](images/connectionEsp32C3.png)

 - Buzzer on GPIO 3
 - Servo on GPIO 6
 - Servo on GPIO 7
 - OLED SDA on GPIO 8
 - OLED SCL on GPIO 9

### OLED 0.96' Display
![OLED Display](images/oled.jpg)

OLED Displays are the most popular and capable option for output information for beginers. The 0.96' display can be found easily and has great graphic capacities, besides beein beautiful. Arduino users could face some difficulties on choosing libraries, but in the microPython environment this is easily solvable. 

### Servo Motors
![Servo motors](images/componentsWemos_servo.JPG)

The open Decabot® robot uses two 360 servo motors to drive its wheels. It's the simplest solution for small robots, since the servo motors didin't require H bridge circuits (they already have those inside!) and can be connected directly to the ESP8266 pins. 

### 3D printed body
![3D printed batch](images/3dprinted_openDecabotMini.jpg)

You can assemble your Open Decabot® using 3D printed parts. The basic chassis uses only 8 3D printed pieces, and can be assembled using a few screws. The 3D files can be found on **3dPrint** folder. 

### Easy 18650 battery for power
![18650 battery](images/18650.png)

By using the expansion shield, it's possible to use a 18650 battery easily, since the expansion has a charging circuit embeded. By choosing a 18650 battery with the compatible connector JST-PH 2.0 (chech voltage before connection), you can have a robot with USB charging capabilites easily.

Also is possible to use a 4 x AA battery support, who can supply up to 6V directly to ESP board. This option simplifies the hardware, since the ESP32 board can hold the maxminum 6 volts, lowering the tension to 3 volts. 

### Easy access to USB ports
There is a hatch at the upper part of the robot who can be used to access the USB port (for firmware/Arduino sketch update), and other wiring and shield needs. 

![Decabot robot conneceted using USB cable to a computer](images/usbConnection_openDecabotMini.jpg)

### Bill of Materials - BOM
- 1 x ESP32 C3 supermini controller
- 2 x Servo 5V 360
- 1 x 0.96' OLED Display
- 1 x ESP32 C3 expansion shield
- 1 x 18650 battery with JST-PH 2.0 connector, OR 1 x support for 4 x AA batteries + 4 x AA batteries
- 7 x screws 3mm, 12mm long
- 2 x rubber o-ring for wheels, size 2" or 50mm (ref: DN50)

## MicroPython
![microPyhton logo](images/MicroPython.png)

We evolute the openDecabot project by choosing to use micrpPython as a programming platform. There are several benefits to beginners and professionals by using python instead C language and Arduino, such as store several codes and libs without deletion, fast upload, and easy reading on python. 

Follow instructions on [microPython](/microPython) .

## Optional Arduino Codes
For legacy reasons we are keeping the Arduino sketches here, so you can use it in your ESP32C3 or in the old project controller, ESP8266. The Arduino sketches can be found on **/ArduinoSketch** folder. You can simply copy this folder inside your Arduino folder on your computer, and open the `.ino` files. 

Remember that the old Decabot platform is based on `ESP8266` chip, in Wemos D1 Mini form factor. Your Arduino IDE must be proper set to manage ESP8266 family. To se if it is ready, go to `Tools` menu, then `Boards`, and look for `ESP8266 boards`. You must find `Wemos D1 Mini` there. If not, google for _installing ESP8266 on Arduino IDE_.

Some sketches uses libraries who must be installed before. See instructions on each sketch how to proceed. 

## 3D project source
The 3D source project was all designed on Tinkercad (yes!), and can be forked using the link below:
[https://www.tinkercad.com/things/cXxCpU8HWDP-opendecabot-mini-v13](https://www.tinkercad.com/things/cXxCpU8HWDP-opendecabot-mini-v13)

![Decabot robot on Tinkercad](images/openDecabot_3d.png)

## Decabot® Trade Mark
Besides this project is open source, the Decabot® name is a registered trademark from Decano Kits Company, and should not be used without proper consent. 

## Open Source Licenses

Open Decabot® project is licensed under CC BY-NC-SA 4.0. You are free to:

- Share — copy and redistribute the material in any medium or format
- Adapt — remix, transform, and build upon the material

Under the following terms:

- Attribution — You must give appropriate credit , provide a link to the license, and indicate if changes were made . You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
- NonCommercial — You may not use the material for commercial purposes .
- ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

![Creative Commons License By NC SA](images/ccByNcSa.png) https://creativecommons.org/licenses/by-nc-sa/4.0/

See more details at [https://github.com/triwaca/openDecabot/blob/main/LICENSE.md](https://github.com/triwaca/openDecabot/blob/main/LICENSE.md)

