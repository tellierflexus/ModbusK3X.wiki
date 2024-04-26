Welcome to the ModbusK3X library documentation !


# Class ModbusK3X
This library define one class, Modbusk3X, which contains all functions for interacting with a Senseair sensor in the K3X family (K30, K33 ELG, BLG...)
```C++
ModbusK3X sensor = ModbusK3X(byte address, HardwareSerial& device, int RS485Pin);
```
## Parameters
* address 
  * Type : Byte
  * Description : Sensor address. You can use 0xFE to address any sensor
* device 
  * Type : HardwareSerial&
  * Description : Serial bus to use. Useful on platform with multiple serial bus.
  * Example : Serial
* RS485Pin
  * Type : int
  * Description : Pin use for enable transmission in the case of the use of a RS485 transceiver (Ex Max485). Default value to  9999 mean no use of this functionality.

# List of functions
## begin()
Initialize communication with the sensor 
Definition : 
```C++
#ModbusK3X.h
...
void begin(int baud = 9600);
...
```
### Parameters 
* baud
  * Type : Int
  * Description : Speed of the transmission. By default K30 and K33 sensors use 9600.

## ModbusCRC()
Calculate CRC used for modbus communication.
Definition : 
```C++
#ModbusK3X.h
...
void modbusCRC(byte *modbusMessage, int len);
...
```
### Parameters 
* modbusMessage
  * Type : Pointer to byte array
  * Description : Location of array containing modbus message
* len
  * Type : int
  * Description : Length of array containing modbus message

