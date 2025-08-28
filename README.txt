# STM32 BluePill Environmental Monitoring Project

## Overview
This project implements an environmental monitoring system using a fake STM32 BluePill microcontroller. The system monitors distance using an ultrasonic sonar sensor and temperature/humidity with a DHT11 sensor. It controls an SG90 servo motor based on conditions (distance ≤ 20cm or temperature ≥ 30°C) and displays data on a 16x2 LCD. A switch toggles between DHT11 and sonar sensor modes.

## Hardware Components
- STM32 BluePill (fake version)
- DHT11 Temperature and Humidity Sensor
- Ultrasonic Sonar Sensor
- SG90 Servo Motor
- 16x2 LCD Display
- Switch (for mode selection)

## Software Tools
- STM32Cube IDE (for code development, though it doesn't recognize the fake BluePill)
- STM32Cube Programmer (used to import code to the fake BluePill)

## Functionality
- **Distance Monitoring**: The ultrasonic sensor measures distance. If the distance is 20cm or less, the SG90 motor activates.
- **Temperature Monitoring**: The DHT11 sensor measures temperature. If the temperature reaches or exceeds 30°C, the SG90 motor activates.
- **Display**: The 16x2 LCD shows current temperature, humidity, distance, and motor status.
- **Mode Switch**: A switch allows toggling between DHT11 (temperature/humidity) and sonar sensor (distance) data display.

## Setup Instructions
1. Connect the hardware components to the STM32 BluePill as per the pinout (see below or schematic).
2. Use STM32Cube IDE to write and configure the code.
3. Export the project and import it into the STM32 BluePill using STM32Cube Programmer, as the IDE does not recognize the fake device.
4. Upload the code and test the system.

## Pinout Configuration
- **DHT11**: Data pin connected to PA1
- **Ultrasonic Sensor**: Trigger to PA0, Echo to PA2
- **SG90 Servo**: Signal pin to PB0
- **16x2 LCD**: Follow I2C or direct pin configuration (adjust based on your wiring)
- **Switch**: Connected to a GPIO (e.g., PB1) to toggle modes
- **Power**: VDD, VSS, VBAT as per BluePill pinout

## Usage
- Power on the BluePill.
- Use the switch to cycle between displaying DHT11 data (temperature/humidity) and sonar data (distance).
- Observe the LCD for real-time updates.
- The servo motor will activate if distance ≤ 20cm or temperature ≥ 30°C.

## Notes
- This is a fake STM32 BluePill, requiring STM32Cube Programmer for code upload due to IDE incompatibility.
- Ensure proper wiring to avoid short circuits, especially with the servo and sensors.
- Adjust code parameters (e.g., distance threshold, temperature limit) in STM32Cube IDE as needed.

## Future Improvements
- Add error handling for sensor failures.
- Implement a buzzer or LED for additional alerts.
- Optimize power consumption for longer operation.