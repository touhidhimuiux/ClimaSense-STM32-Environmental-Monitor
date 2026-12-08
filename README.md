
<div align="center">

# 🌡️ ClimaSense
### STM32 Temperature & Humidity Monitoring System

**Monitor the environment. Detect temperature conditions. Visualize through LEDs.**

Built with STM32F103C8T6 · DHT11 · Embedded C

</div>



## 🌍 About the Project

**ClimaSense** is a simple embedded environmental monitoring system developed using the **STM32F103C8T6 Blue Pill** and **DHT11 temperature and humidity sensor**.

It measures surrounding temperature and relative humidity, processes the sensor data, and provides an instant visual indication of temperature conditions through three LEDs.

The project demonstrates how a microcontroller can interact with real-world sensors, process environmental data, and control hardware outputs automatically.

## ⚡ How It Works

The system follows a continuous monitoring process:

1. **Initialize:** Configure the STM32 GPIO pins and TIM1 timer.
2. **Measure:** Read temperature and humidity from the DHT11 sensor.
3. **Validate:** Verify the received sensor data using checksum validation.
4. **Process:** Compare the measured temperature with predefined thresholds.
5. **Indicate:** Activate the corresponding LED based on the temperature condition.
6. **Repeat:** Perform the monitoring cycle every 2 seconds.

## 🌡️ Temperature Status Indicators

The system uses three LEDs to provide a simple visual representation of environmental temperature.

| Temperature | Environmental Status | LED |
|:---:|:---:|:---:|
| Below 15°C | 🔵 Low Temperature | Blue |
| 15°C – 24°C | 🟢 Normal Temperature | Green |
| 25°C or Above | 🔴 High Temperature | Red |

## 🔧 Hardware Components

| Component | Quantity |
|:---|:---:|
| STM32F103C8T6 Blue Pill | 1 |
| DHT11 Temperature & Humidity Sensor | 1 |
| Blue LED | 1 |
| Green LED | 1 |
| Red LED | 1 |
| Current-Limiting Resistors | 3 |
| Breadboard & Jumper Wires | As required |

## 🔌 Hardware Connections

| Component | STM32 Pin |
|:---|:---:|
| DHT11 Data | PB9 |
| Blue LED | PA7 |
| Green LED | PA4 |
| Red LED | PA1 |

*Note: Connect the LEDs through suitable current-limiting resistors. Ensure the DHT11 data line has the required pull-up resistor.*

## 💻 Technology Stack

| Category | Technology |
|:---|:---|
| Microcontroller | STM32F103C8T6 |
| Sensor | DHT11 |
| Programming Language | Embedded C |
| Development IDE | STM32CubeIDE |
| Peripheral Library | STM32 HAL |
| Timer | TIM1 |
| System Clock | 72 MHz |

## ⚙️ Key Technical Implementations

- **Sensor Communication:** GPIO-based communication with the DHT11 sensor.
- **Timer Configuration:** TIM1-based microsecond delay generation.
- **Data Processing:** Extraction of temperature and humidity measurements.
- **Data Validation:** Checksum verification for received sensor data.
- **GPIO Control:** Automatic LED switching based on temperature thresholds.
- **Periodic Monitoring:** Repeated sensor readings at two-second intervals.

## 🎯 Project Objectives

- Understand STM32 microcontroller programming.
- Interface environmental sensors with STM32.
- Implement timer-based communication techniques.
- Process and validate real-world sensor data.
- Control external hardware using GPIO outputs.
- Develop practical embedded systems experience.

## 🚀 Future Improvements

- Integrate a 0.96-inch I2C OLED display.
- Display real-time temperature and humidity readings.
- Add more environmental sensors.
- Implement environmental data logging.

## 📚 Reference & Acknowledgement

The DHT11 communication implementation and STM32CubeIDE configuration are based on the educational tutorial by MicroPeta.

- [Original Tutorial – MicroPeta](https://www.micropeta.com/)
- [YouTube – Nizar Mohideen](https://www.youtube.com/@NizarMohideen/videos)

Credit is given to the original tutorial author for the referenced implementation.

