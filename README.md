# ESP32-Based Indoor Environmental Monitoring and Occupancy Tracking System

**Project Type:** M.Sc. Research Project-I  
**Department:** Electronic Science, Fergusson College, Pune  
**Development Status:** Research and Methodology Stage  
**Project Year:** 2026–2027

## 1. Introduction

This project proposes an ESP32-based system for monitoring indoor environmental conditions and tracking room occupancy over time.

The system aims to acquire multiple environmental parameters, record timestamped sensor readings, detect entry and exit events, and provide a convenient way to review collected data.

## 2. Objectives

- Develop a low-cost ESP32-based data acquisition system.
- Monitor indoor temperature, humidity, CO₂, particulate matter and light intensity.
- Detect room entry and exit events using IR beam sensors.
- Implement timestamped data logging using an RTC and MicroSD card.
- Develop a local Wi-Fi webpage for data visualization.
- Evaluate logging completeness, clock drift and occupancy-counting accuracy.

## 3. Proposed Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main microcontroller |
| DHT22 | Temperature and humidity |
| MH-Z19C | CO₂ measurement |
| PMS5003 | PM2.5 and PM10 measurement |
| BH1750 | Light intensity |
| Dual IR beam sensors | Entry and exit detection |
| DS3231 RTC | Date and time |
| MicroSD module | Data storage |
| OLED display | Live readings |

## 4. Proposed System Architecture

Sensor data acquisition → Timestamping → Data processing → MicroSD logging → OLED display and local Wi-Fi webpage.

## 5. Research Methodology

1. Literature review and identification of the research gap.
2. Hardware design and sensor interfacing.
3. Development of the ESP32-based data acquisition system.
4. Implementation of timestamped data logging.
5. Comparison of buffered and conventional logging approaches.
6. Experimental testing and data analysis.

## 6. Proposed Evaluation

- Data logging completeness.
- RTC clock drift.
- Entry and exit counting accuracy.
- System reliability during extended operation.

## 7. Technologies and Tools

- ESP32
- Arduino IDE / ESP-IDF
- Embedded C/C++
- UART, I2C, SPI and GPIO
- Wi-Fi and HTTP
- MicroSD data logging
- MATLAB / Python for data analysis

## 8. Development Status

Currently in the research and methodology phase. Literature review, research gap identification, proposed system architecture and project presentation have been prepared. Hardware implementation and experimental validation are planned as subsequent stages.

## 9. Project Contributors

- Uday Patil
- Amol Kapadne

---

*This repository will be updated progressively with circuit diagrams, firmware, experimental data, analysis and project documentation as development proceeds.*
