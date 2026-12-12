# Custom PCB

Two-layer board for the Smart Parcel Custody Tag, 132 x 53 mm, designed in Altium Designer 26.

- `altium/` project, schematic and PCB source files
- `gerbers/` Gerber and drill files (PCB1.GTL top copper, PCB1.GBL bottom copper, PCB1.GM1 board outline, PCB1.TXT drill)

Circuit: ESP32-DevKitC V4 on headers, with plug-in modules for the MPU-6050 (I2C), RC522 RFID reader (SPI), OLED (second I2C bus), DHT11 (1-wire) and a light sensor (ADC). One 5 V input feeds the ESP32; all logic runs on its 3.3 V rail, with decoupling capacitors at the reader.
