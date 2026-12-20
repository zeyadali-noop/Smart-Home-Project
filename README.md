# Smart-Home-Project
Full Smart Home project including the hardware components, code, schematic design and PCB layout, and mechanical design
---------------------------------------
Smart home project using these components

LCD —-> Analog pins A4 , A5 hardware pins of the Arduino ,SDA is A4, SCL is A5
————————————
Rain sensor —-> Analog pin A3 , it has 4pins (VCC,GND,Do,Ao) you can connect Ao or Do ,but in our project we connected Ao only.
———————————————
2 Servos ——> pins (VCC,GND,D pin ) , it has an internal potentiometer resistor sensor to calculate the angle .
—————————————-
LDR ——->(VCC,GND,Do) and is connected to A7 pin
—————————————-
———-> adjustable buck converter adjusted to give 5. Volts feeds every component in our project 
———————————
Led and resistor ——> positive is connected to Analog pin as we don’t have any digital pin lift
————————————-
Keypad 3x4 ———->  connected from (D2 -D8)
First 4 pins are rows, the other 3 are columns 
——————————————
Fuse ———-> to protect the circuit from shorts.
—————————————
 2 caps ————-> one for each servo to protect the pin connected to each one when the servo stalls.
———————-
2 resistors —-> connecting to each data pin of the 2 servos 
—————-
DHT11 —->(VCC,DATA,GND) connected to D11
