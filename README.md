# Smart Home Automation Model (SHA_Model)

An Arduino Uno R3-based Smart Home Automation prototype designed to demonstrate household automation through environmental sensing, motion detection, lighting control, ventilation and servo-based actuation.

## 📌 Project Overview

The Smart Home Automation Model demonstrates how embedded systems can be integrated into a miniature household environment to automate different operations.

The project uses an Arduino Uno R3 as its primary microcontroller, interfacing with multiple sensors and electronic components.

## 🎯 Objectives

- Demonstrate the application of embedded systems in home automation.
- Implement environmental monitoring using sensors.
- Demonstrate motion detection using a PIR sensor.
- Integrate automated lighting and ventilation control.
- Implement servo-based actuation.
- Explore keypad-based user interaction.

## 🔧 Hardware Components

| No. |           Component                 |
|-----|-------------------------------------|
|  1  | Arduino Uno R3                      |
|  2  | LDR Sensor                          |
|  3  | PIR Sensor                          |
|  4  | DHT22 Temperature & Humidity Sensor |
|  5  | 4-Channel 5V Relay Module           |
|  6  | Servo Motor                         |
|  7  | Keypad                              |
|  8  | 5V DC Motor                         |
|  9  | LED Bulbs                           |
|  10 | 4-Way Fan                           |
|  11 | Jumper Wires                        |

## 🔌 Pin Configuration

|   Component    | Arduino Pin |
|----------------|-------------|
| LDR Sensor     |      A0     |
| PIR Sensor     |      D2     |
| DHT22          |      D3     |
| Relay IN1      |      D4     |
| Relay IN2      |      D5     |
| Indication LED |      D6     |
| Servo Motor    |      D7     |
| Room LED       |      D8     |
| DC Motor       |    D9 (PWM) |
| Keypad         | A1, A2, A3, A4, D10, D11, D12, D13 |

*Note: Pin assignments are based on the available project connection records and are subject to verification against the original hardware.*

## 🛠️ Tools & Technologies

- Arduino Uno R3
- Embedded C/C++ (Arduino environment)
- Electronic sensors and actuators
- Circuit design and hardware prototyping

## 📂 Repository Structure

```text
SHA_Model/
├── README.md
├── Hardware/
│   ├── Schematic/
│   ├── Components/
│   └── Images/
├── Documentation/
└── Firmware/
```

## 📊 Project Status

**Status:** Hardware Prototype – Documentation in Progress

The original firmware source code is currently unavailable. Hardware connections and schematic documentation are being reconstructed from the available project records.

## 🚀 Future Improvements

- Reconstruct and document the circuit schematic.
- Develop and document the Arduino firmware.
- Improve power management and hardware integration.
- Expand automation and monitoring capabilities.
- Document the complete prototype implementation.

## 👨‍💻 Contributions

This repository documents the development and implementation of the Smart Home Automation Model.

---

*Project documentation is being updated as additional hardware details and design files become available.*
