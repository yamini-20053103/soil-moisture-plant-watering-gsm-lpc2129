# soil-moisture-plant-watering-gsm-lpc2129
# Soil Moisture Based Plant Watering System with GSM Alert using LPC2129

## 1. Project Overview

The Soil Moisture Based Plant Watering System with GSM Alert is an embedded systems project developed using the ARM7 LPC2129 microcontroller and a SIM800/SIM900 GSM module.

A soil moisture sensor placed in the soil continuously tells the LPC2129 whether the soil is **DRY** or **WET**. When the soil becomes dry, the microcontroller switches ON a DC water pump through an L293D motor driver, glows a red LED and sends the SMS **"SOIL-DRY,WATERING STARTED"** to the owner. When the soil becomes wet, the pump is switched OFF, a green LED glows and the SMS **"SOIL-WET,WATERING DONE"** is sent.

The soil condition is also shown on a 16×2 LCD. The owner can send the command **"STATUS"** from any mobile phone at any time, and the system replies with the current soil condition and pump state.

The system saves water and provides a low-cost, wireless irrigation and monitoring solution for homes, gardens and terrace plants.

![Block diagram](images/block_diagram.png)

## 2. Objectives

- To develop an automatic plant watering system based on soil moisture.
- To read the soil condition using a digital soil moisture sensor.
- To switch a DC water pump ON and OFF automatically using an L293D motor driver.
- To display the soil condition on a 16×2 LCD.
- To indicate DRY and WET soil using a red LED and a green LED.
- To send SMS alerts to the owner using the GSM module whenever the soil condition changes.
- To allow the owner to request the current status by sending the SMS command "STATUS".
- To establish UART communication between the LPC2129 and the GSM module.

## 3. Features

- Fully automatic watering based on soil moisture.
- Wireless SMS alerts using the SIM800/SIM900 GSM module.
- Remote status check using the "STATUS" SMS command.
- LCD-based display of the soil condition.
- Red LED for DRY soil and green LED for WET soil.
- Interrupt-driven UART0 reception of GSM responses.
- Unread-SMS polling about every 5 seconds so commands are not missed.
- Automatic SIM inbox clean-up after replying.
- SMS is sent only when the soil condition changes, so there are no repeated messages.
- Single-file Embedded C firmware for Keil µVision.

## 4. Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2129 ARM7 Microcontroller | Main processing unit |
| SIM800 / SIM900 GSM Module | Sends alert SMS and receives the STATUS command |
| SIM Card | GSM network connectivity |
| Soil Moisture Sensor (digital output) | Detects whether the soil is DRY or WET |
| 16×2 LCD Display (HD44780) | Displays the soil condition |
| L293D Motor Driver | Drives the water pump from the 3.3V GPIO signals |
| DC Motor (Water Pump) | Waters the plant |
| Red LED | DRY soil indication |
| Green LED | WET soil indication |
| Power Supply (3.3V / 5V / 12V, 2A) | Powers the controller, GSM module, LCD and pump |
| Connecting Wires | Circuit connections |

## 5. Software Requirements

| Software | Purpose |
|---|---|
| Keil µVision | Embedded C coding and compilation |
| Flash Magic | Programming the LPC2129 |
| Embedded C | Microcontroller programming |
| UART | Serial communication with the GSM module |
| GSM AT Commands | GSM module configuration and control |

## 6. Pin Connections

The LPC2129 communicates with the external devices using its GPIO pins and the UART0 peripheral.

| Module | LPC2129 Pin | Function |
|---|---|---|
| GSM Module RX | P0.0 (TXD0) | Transmits serial data to the GSM module |
| GSM Module TX | P0.1 (RXD0) | Receives serial data from the GSM module |
| Soil Moisture Sensor (DO) | P0.3 (input) | LOW = WET, HIGH = DRY |
| L293D Input (Pump_2) | P0.4 (output) | Pump control |
| L293D Input (Pump_1) | P0.5 (output) | Pump control |
| Green LED | P0.6 (output) | Active-low, ON when soil is WET |
| Red LED | P0.7 (output) | Active-low, ON when soil is DRY |
| LCD RS | P0.8 (output) | Register selection |
| LCD Enable | P0.9 (output) | LCD enable control |
| LCD Data Lines D4 - D7 | P0.10 - P0.13 (output) | 4-bit data bus |

The GSM module, LPC2129 and power supply must share a common ground. The LCD RW pin is connected to GND because the firmware only writes to the LCD.

## 7. Working Principle

The system works by reading the soil moisture sensor and controlling the pump, while the GSM module keeps the owner informed.

### Step 1: System Initialization

- The LPC2129 is powered ON.
- The GPIO pins are configured for the LEDs, the pump control pins and the LCD. The sensor pin is configured as an input.
- UART0 is initialized at 9600 bps and the UART0 receive interrupt is enabled.
- The LCD is initialized and shows "GSM STARTING..." for 10 seconds, so that the GSM module can register on the network.
- The GSM module is initialized with AT commands: `AT`, `ATE0`, `AT+CMGF=1`, `AT+CNMI=2,2,0,0,0` and `AT+CMGD=1,4`.
- The LCD shows "SOIL MOISTURE" and the system starts monitoring.

### Step 2: Soil Moisture Sensing

- The microcontroller continuously reads the sensor output on P0.3.
- A LOW level means the soil is WET, and a HIGH level means the soil is DRY.
- The firmware acts only when the soil condition changes from the previous reading.
- The first reading after power ON is always treated as a change, so the owner receives the current soil condition by SMS right after start-up.

### Step 3: Soil Becomes DRY

When the sensor reports DRY soil:

- The pump is switched ON (P0.5 HIGH, P0.4 LOW).
- The red LED is switched ON and the green LED is switched OFF.
- The LCD displays "SOIL-DRY,WATERING STARTED".
- The SMS "SOIL-DRY,WATERING STARTED" is sent to the owner.

### Step 4: Soil Becomes WET

When the sensor reports WET soil:

- The pump is switched OFF (P0.5 and P0.4 both HIGH).
- The green LED is switched ON and the red LED is switched OFF.
- The LCD displays "SOIL-WET,WATERING DONE".
- The SMS "SOIL-WET,WATERING DONE" is sent to the owner.

### Step 5: STATUS Command from the Owner

- The owner sends an SMS containing the word "STATUS" to the SIM card in the GSM module.
- The UART0 interrupt collects the incoming message and the firmware detects the keyword. The check is not case-sensitive.
- The microcontroller replies with the current soil condition and pump state.
- The SIM inbox is then cleared with `AT+CMGD=1,4`.

**Example Messages:**

| Received SMS | Result |
|---|---|
| STATUS | Reply with current soil condition and pump state |
| status | Reply with current soil condition and pump state |
| Please send status | Reply with current soil condition and pump state |
| Hello | No reply |

### Step 6: Reliable SMS Sending

- The firmware sends `AT+CMGS` with the owner number and waits up to 3 seconds for the `>` prompt.
- The message text is sent, followed by Ctrl+Z (character 26).
- The firmware then waits up to 10 seconds for the `+CMGS` confirmation or an `ERROR` response.
- About every 5 seconds, `AT+CMGL="REC UNREAD"` is sent so that an unread STATUS command is never missed.

## 8. GSM Module – SIM800 / SIM900

The SIM800 and SIM900 are GSM/GPRS modules used for wireless communication through a cellular network. They support SMS, voice calls and GPRS data transfer.

In this project the GSM module is used to send alert SMS messages to the owner and to receive the STATUS command, using AT commands over UART0.

### Important AT Commands

| AT Command | Description |
|---|---|
| `AT` | Checks communication with the GSM module |
| `ATE0` | Turns command echo OFF |
| `AT+CMGF=1` | Configures SMS text mode |
| `AT+CNMI=2,2,0,0,0` | Pushes new SMS directly to the serial port |
| `AT+CMGS` | Sends an SMS to the given number |
| `AT+CMGL="REC UNREAD"` | Lists unread received messages |
| `AT+CMGD=1,4` | Deletes all stored messages |

## 9. Communication Protocol

### UART (Universal Asynchronous Receiver Transmitter)

UART is a serial communication protocol used to transfer data between electronic devices. In this project it connects the LPC2129 and the GSM module at 9600 bps.

- The LPC2129 sends AT commands and SMS text to the GSM module.
- The GSM module sends responses and incoming SMS information back.
- A UART0 receive interrupt collects the incoming bytes into a line buffer, so the main program never waits for serial data.
- The interrupt handler detects the `>` prompt, `+CMT` / `+CMGL` message headers, the STATUS keyword, and `+CMGS` / `ERROR` responses.

### GPIO (General Purpose Input/Output)

- P0.3 is used as a GPIO input to read the soil moisture sensor.
- P0.4 and P0.5 control the L293D motor driver for the pump.
- P0.6 and P0.7 control the green and red LEDs.
- P0.8 to P0.13 drive the 16×2 LCD in 4-bit mode.

## 10. Expected Output

The system produces different outputs depending on the soil condition and the received SMS.

### Case 1: System Start-up

- LCD displays "GSM STARTING..." for 10 seconds, then "SOIL MOISTURE".
- The owner receives the SMS matching the current soil condition.

### Case 2: Soil Becomes DRY

- Pump turns ON.
- Red LED turns ON, green LED turns OFF.
- LCD displays "SOIL-DRY,WATERING STARTED".
- Owner receives the SMS `SOIL-DRY,WATERING STARTED`.

### Case 3: Soil Becomes WET

- Pump turns OFF.
- Green LED turns ON, red LED turns OFF.
- LCD displays "SOIL-WET,WATERING DONE".
- Owner receives the SMS `SOIL-WET,WATERING DONE`.

### Case 4: STATUS Command While Soil Is DRY

- Owner sends `STATUS`.
- Owner receives the SMS `CURRENT: SOIL-DRY, PUMP ON`.

### Case 5: STATUS Command While Soil Is WET

- Owner sends `STATUS`.
- Owner receives the SMS `CURRENT: SOIL-WET, PUMP OFF`.

## 11. Applications

- Home gardens and terrace plants.
- Smart agriculture and small farms.
- Greenhouses and nurseries.
- Remote irrigation monitoring.
- Water-saving irrigation systems.
- Institutional and public garden maintenance.

## 12. Limitations and Future Enhancements

### Limitations

- The system depends on GSM network availability.
- SMS delivery may experience network delays.
- Sending an SMS can take several seconds, during which the soil is not monitored.
- The sensor gives only a digital DRY / WET output, so the moisture threshold is fixed by the sensor module.
- The pump runs until the soil becomes wet and has no run-time limit.
- Any received message containing the word "STATUS" triggers a reply, and the sender number is not verified.
- Alerts are always sent to the single owner number defined in the firmware.

### Future Enhancements

- Analog moisture sensing using the on-chip ADC with adjustable thresholds.
- Sender-number verification for incoming commands.
- Water-tank level sensor and pump run-time limit for dry-run protection.
- SMS commands for manual pump ON / OFF.
- Relay or MOSFET stage to drive larger pumps.
- Support for multiple sensors and plant zones.
- Solar power for outdoor use.

## 13. Advantages

- Saves water by watering only when the soil is dry.
- Reduces manual effort and prevents forgotten watering.
- Works without Wi-Fi or internet, using ordinary SMS.
- Keeps the owner informed from anywhere with mobile coverage.
- Provides both local (LCD, LEDs) and remote (SMS) indication.
- Low-cost and easy to build.
- Demonstrates practical embedded interfacing with an ARM7 microcontroller.

## 14. How to Run the Project

1. Download or clone the project repository.
2. Open Keil µVision and create a project for the LPC2129 target device.
3. Add `src/main.c` to the project.
4. In `main.c`, set `OWNER_NUMBER` to your own mobile number with the country code.
5. Set the peripheral clock to 15 MHz, build the project and verify that there are no compilation errors.
6. Generate the HEX file from the Keil project.
7. Program the LPC2129 using Flash Magic. UART0 is shared with the GSM module, so disconnect the GSM TX / RX lines while programming through UART0.
8. Make the hardware connections as given in the pin connection table.
9. Insert a SIM card in the GSM module and make sure the module has a proper power supply and network coverage.
10. Power ON the system and wait about 10 seconds for GSM initialization.
11. Place the soil moisture sensor in dry soil and observe the pump, red LED, LCD message and SMS alert.
12. Add water to the soil and observe the pump turning OFF, the green LED, the LCD message and the SMS alert.
13. Send the SMS `STATUS` from your mobile phone and check the reply.

## 15. Conclusion

The Soil Moisture Based Plant Watering System with GSM Alert using LPC2129 provides automatic irrigation with remote monitoring using the GSM network.

The system reads the soil condition, switches the water pump through an L293D driver, shows the status on an LCD and LEDs, and informs the owner by SMS. The owner can also request the current soil condition and pump state with the "STATUS" command.

This project demonstrates practical implementation of Embedded C programming, GSM interfacing, UART interrupt handling, GPIO control and ARM7 microcontroller technology.
