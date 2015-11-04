#Sensor de Temperatura y Humedad

### Datasheet/Especificaciones:
[DHT Datasheet](https://www.adafruit.com/datasheets/Digital%20humidity%20and%20temperature%20sensor%20AM2302.pdf)
* Power Supply: 3.3-5.5V
* Output Signal: Digital signal via 1-wire bus
* Sensing element: Polymer humidity capacitor
* Operation range: humidity 0-100%RH, temeperature -40~80 Celcius
* Accuracy: humidity 0.1%RH, temperature +/-0.5 Celsius
* Resolution: humidity +/-1%RH, temperature +/-0.2 Celsius

### Pinout:
![dht22](http://www.electroschematics.com/wp-content/uploads/2015/02/DHT22-PinOut.png)

### Arduino
Resistencia: 10K (aunque se puede usar desde 1K)
![Arduino+DHT22](https://plot.ly/static/img/workshop/arduino-dht22-temperature-hookup.svg)

_Credito: https://plot.ly/arduino/dht22-temperature-tutorial/_

### Librerías y Ejemplos
[Arduino DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)

[RobTillaar - DHTlib](https://github.com/RobTillaart/Arduino/tree/master/libraries/DHTlib) menciondo en [Arduino Playground](http://playground.arduino.cc//Main/DHTLib)