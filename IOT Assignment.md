 IoT Assignment 02-07-2026
 
Tanish Uppal
 
Question 1: Controller Choice for Smart Irrigation
For a system requiring data transmission to a mobile app every 5 seconds , the ESP32 is the definitive choice.
● The "Why": The ESP32 utilizes a dual-core Tensilica Xtensa processor (PRO_CPU and APP_CPU). This is critical because managing a Wi-Fi stack is incredibly resource-intensive. You can assign the Wi-Fi transmission to Core 0 while Core 1 continuously monitors soil moisture and handles the water pump logic without being blocked by network latency. An Arduino UNO is single-core and lacks native networking; adding an external shield introduces communication bottlenecks (via AT commands over UART) and increases code complexity and failure points.
 
● No Internet Scenario: If internet connectivity was completely removed, the Arduino UNO becomes highly viable due to its extreme 5V robustness and simplicity. However, if the "mobile application" requirement remains (meaning local Bluetooth is needed), the ESP32 still wins due to its integrated BLE (Bluetooth Low Energy) radio.
Question 2: Factory Communication Protocols
Managing 500 sensors across a massive 2 km industrial footprint requires a highly specific topology.
● Wi-Fi: High bandwidth, but fails beyond 50-100 meters. Power-hungry.
● Bluetooth: strictly short-range (10-30 meters). Unsuitable for facility-wide deployment.
● LoRa (Long Range): Uses sub-gigahertz radio frequency bands. Excellent range (up to 15+ km) and exceptional penetration through concrete factory walls, but possesses very low bandwidth (measured in bytes per second).
● MQTT: This is a software application-layer protocol, not a physical hardware layer.
● The Solution: A LoRaWAN to MQTT Bridge architecture. The 500 edge nodes should use LoRa to transmit their small telemetry payloads (temperature, machine status) to a few strategically placed central gateways. These gateways, wired into the factory’s main power and Ethernet/Wi-Fi, will translate the LoRa packets into MQTT messages and publish them to a central broker (like Mosquitto) for real-time monitoring.
Question 3: Troubleshooting Impossible Sensor Values
When a sensor reports physically impossible extremes (-120°C or 300°C) , you must systematically isolate the hardware and software layers:
1. Wiring (Floating Pins): If a ground or data wire is loose, the microcontroller's ADC pin will "float," acting like a tiny antenna that picks up ambient electromagnetic interference. This is the most common cause of wild, fluctuating values.
2. Software (Data Types): Check for integer overflow. If you are storing a high-resolution analog reading in an 8-bit integer, it will roll over and produce fixed, incorrect extremes. Also, verify the linear conversion formula (y=mx+b) mapping voltage to temperature.
3. Power Supply: A degraded battery or noisy voltage regulator can cause voltage droop. If the ADC reference voltage drops, the relative sensor readings will spike artificially high.
4. ADC Validation: Bypass the sensor entirely. Apply a known, stable 3.3V from a bench power supply to the ADC pin. If the software doesn't read the expected max value, the ESP32's internal ADC is damaged.
Question 4: Maximizing ESP32 Battery Life
To achieve a six-month lifespan on battery , you must aggressively manage the power budget:
● Hardware: Desolder all power-indicating LEDs on the development board—they constantly draw 5-10mA. Replace standard voltage regulators (like the AMS1117) with ultra-low quiescent current LDOs (like the HT7333), which consume microamps instead of milliamps while idle.
● Software (The ULP Coprocessor): Use the ESP32's Deep Sleep mode coupled with its Ultra-Low Power (ULP) coprocessor. The main CPU shuts down completely (drawing ~10µA), while the ULP coprocessor stays awake to poll the weather sensors. Only when a significant threshold is crossed, or a set timer expires (e.g., every 30 minutes), does the ULP wake the main dual-core CPU to connect to Wi-Fi, transmit the payload, and instantly go back to sleep.
Question 5: Automatic Braking System Communication
For mission-critical, near-zero delay systems like automotive braking , you must use CAN Bus (Controller Area Network). Wireless protocols (Wi-Fi/Bluetooth) suffer from packet loss and variable latency. Standard wired protocols like I2C or UART lack robust fault tolerance. CAN Bus is fundamentally designed for vehicles; it uses differential signaling (highly resistant to electrical noise from engines) and hardware-level arbitration. This means if the brake sensor and the radio send a message at the exact same microsecond, the CAN hardware physically guarantees the higher-priority safety message overwrites the lower-priority audio message without any CPU intervention or delay.
Question 6: Classroom Temperature Measurement
To find the true ambient average of a room with dimensions a×a×b using one sensor:
● Placement: Position it at the geometric center: coordinates (a/2,a/2,b/2). In a practical sense, this usually means suspended from the ceiling to about 1.5 meters off the ground, or mounted on an internal pillar.
PDF
● Consequences of Poor Placement: Because of thermal stratification (hot air rises, cold air sinks), placing the sensor too close to the ceiling b will result in artificially high readings. Placing it near an external wall or window subjects it to solar thermal gain, tricking the HVAC system into aggressively cooling a room that is already freezing at the floor level.
Question 7: Analog vs. Digital Sensors
Analog sensors excel when computational overhead must be zero and latency must be instantaneous. Digital sensors (like an I2C temperature probe) require the CPU to send a clock signal, request a register, wait for an internal ADC conversion, and read back the bytes. This takes milliseconds. In contrast, an analog current sensor can be fed directly into a hardware comparator. If a motor draws too much current, the analog voltage trips the comparator, shutting down the system in nanoseconds before the microcontroller's software even realizes an error occurred.
Question 8: Architecture and Failure Points
Architecture: Physical Environment → Sensor Node (Transducer + ADC) → Microcontroller (Edge Processing) → Transport Layer (Wi-Fi/MQTT) → Cloud Backend (AWS/Azure) → User Interface (React Native App).
Failure Points & Hardened Solutions:
 
1. Sensor Node (Hardware Degradation): Solution: Implement a software "sanity check." If the sensor reads an impossible jump (e.g., ambient temp goes from 20°C to 80°C in one second), the software flags an error instead of acting on it.
2. Microcontroller (Memory Leaks/Hangs): Solution: Enable the Hardware Watchdog Timer (WDT). If the main loop() fails to execute for more than 3 seconds due to a crash, the hardware physically resets the CPU.
3. Transport Layer (Router offline): Solution: Implement a local LittleFS/SPIFFS ring buffer to spool data to flash memory until the connection is restored.
4. Cloud Backend (Server Outage): Solution: Design the UI to cache the last known good state and clearly indicate to the user exactly when the data was last updated to prevent dangerous misinterpretations.
Question 9: Security Vulnerabilities
A compromised Wi-Fi network opens the door to Packet Sniffing (stealing telemetry), Man-in-the-Middle (MITM) attacks (altering payload data before it reaches the server), and Botnet induction (hijacking the ESP32 to participate in DDoS attacks).
Five robust security solutions:
1. TLS 1.2/1.3 Encryption: Never send plain HTTP or basic MQTT. Force MQTTS (MQTT over SSL) so payloads are encrypted.
2. Certificate Pinning: Hardcode the cloud server's digital certificate fingerprint into the ESP32 firmware to completely prevent MITM attacks.
3. Secure Boot: Enable the ESP32's eFuse Secure Boot feature. This ensures the device will only run firmware cryptographically signed by your specific developer key, blocking malicious OTA updates.
4. Network Isolation: Deploy IoT devices on a dedicated VLAN (Virtual Local Area Network), physically segregating them from the main corporate or home network.
5. Disable Unused Interfaces: Turn off the Bluetooth stack and OTA Web-Server routes when not actively needed by the software.
Question 10: ESP32 Interface Conflicts
Running a DHT11, ultrasonic sensor, OLED, relay, and moisture sensor creates severe bottlenecks:
● The Conflict: The DHT11 and Ultrasonic sensors require exact microsecond timing to measure returning pulses. An OLED display updating over I2C is a very slow, blocking operation. If a pulse arrives while the screen is drawing, the reading is corrupted. Furthermore, a relay coil snapping shut causes massive electromagnetic flyback, often resetting the ESP32.
● The Solution: * Software: Utilize FreeRTOS on the ESP32. Pin the time-sensitive sensor reading tasks to Core 1 with high priority. Pin the slow OLED rendering and Wi-Fi tasks to Core 0 with lower priority.
○ Hardware: Opto-isolate the relay module and power it from a completely separate 5V rail, ensuring its electrical noise never reaches the ESP32's logic pins.
Question 11: Preventing Data Loss During Outages
If the cloud is unreachable for 12 hours , you need a robust caching strategy:
1. Timestamping: The ESP32 must have a battery-backed RTC (Real-Time Clock) module (like the DS3231) to timestamp readings accurately while offline.
2. Circular Buffering: Allocate a specific partition in the ESP32's flash memory (LittleFS) as a circular buffer.
3. Queue Logic: Write telemetry data to this file locally. When Wi-Fi restores, spawn a background FreeRTOS task to read the file, publish the old data via MQTT (using the historical timestamps), and delete the lines once an MQTT PUBACK (Publish Acknowledge) is received from the server.
Question 12: Five-Year Reliability
To ensure a five-year lifespan without human intervention , industrial standards must be met:
● Hardware: Standard flash memory degrades after 10,000-100,000 write cycles. If you write logs every minute, the memory will die within months. Use external FRAM (Ferroelectric RAM) for continuous, infinite-cycle data logging. Pot the entire enclosure in epoxy resin to make it 100% waterproof and vibration-proof.
● Software: Implement Dual-Bank OTA. Partition the memory into two halves. If an OTA update downloads and crashes, the bootloader automatically detects the failure and reverts to the previously working partition, preventing the device from being permanently bricked in the field.
Question 13: "Smart" vs. "Intelligent"
Yes, an IoT system can absolutely be "smart" without using AI.
● Smart: Refers to connectivity, remote visibility, and deterministic logic. A smart irrigation system that waters the lawn because a soil moisture sensor dropped below 30% is operating on strict if/else rules. It is highly capable, but rigid.
● Intelligent: Refers to predictive modeling and machine learning. An intelligent irrigation system would use an ML model to analyze the soil moisture, check the API for tomorrow's weather forecast, and decide not to water the lawn today because it predicts an 80% chance of heavy rain tomorrow, thereby saving water.
Question 14: Polling vs. Interrupts
● Polling: The loop() constantly asks a pin, "Are you HIGH yet? How about now?" This consumes 100% CPU cycles, burns battery, and can easily miss a fleeting signal (like a fast RPM encoder) if the processor is busy executing a delay().
● Interrupts: The CPU handles other tasks or sleeps. When the pin state changes, the hardware forces the CPU to pause, jump to an Interrupt Service Routine (ISR), execute a rapid command, and return. Interrupts are mandatory for battery-powered IoT devices and systems reading high-frequency pulses (like flow meters).
Question 15: Engineering Trade-offs
Whether you are designing a basic environmental monitor or developing a complex, humanoid-form robotics project executing embedded C routines, you are constantly balancing competing variables:
1. Power vs. Real-Time Resolution: Putting a device into Deep Sleep for 15 minutes saves massive amounts of battery, but blinds you to transient events that happen while it sleeps.
2. Cost vs. Sensor Drift: Using a $2 DHT11 sensor keeps prototype costs low, but its humidity readings will permanently drift out of calibration within a year. A $15 industrial Sensirion probe maintains accuracy but destroys the budget at scale.
3. Complexity vs. Stability: Building a custom OTA update system gives you total control, but introduces the risk of bricking the device. Using a managed service (like AWS IoT Core) is highly stable but locks you into their expensive ecosystem.
Question 16 & 17: Flowchart Logic Overview
(Note: Since you requested text solutions, here is how you structure the logic for your drawn flowcharts)
Q16 Local Storage Logic:
● Start → Read Sensors (I2C) → Decision: Is WiFi Connected?
● If NO: Serialize Data to JSON → Write to SPIFFS File → Sleep → Loop.
● If YES: Decision: Does SPIFFS File Exist?
○ If YES: Open File → Transmit Data (MQTT) → Delete File.
○ If NO: Transmit Real-Time Data (MQTT).
● Sleep → Loop.
Q17 OTA Error Handling Logic:
● Start OTA Request → Download Binary to Inactive Partition → Calculate MD5 Hash.
● Decision: Does Hash Match Server?
● If NO: Abort → Clear Partition → Log Error → Reboot to Old Firmware.
● If YES: Set Boot Partition Flag → Reboot Device → Initialize New Firmware.
Does breaking down the failure points and architectures like this help clarify the systems-level thinking required for these setups?
 
 

