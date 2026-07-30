# Smart Staffroom Project

This repository contains the source code, simulation files, and documentation for the **Smart Staffroom** project. 

The system is designed to provide automated access control (smart lock) and other smart features like a Real-Time Clock, PIR sensor testing, and a Smart Notice Board using an LPC2148 (ARM7) microcontroller.

## Directory Structure

- `code/`: Contains the C source code for the microcontroller. (`slock.c` implements keypad password entry, LCD display, and motor control for the lock).
- `simulations/`: Contains Proteus (`.pdsprj` and `.zip`) simulation files for the various components (lock system, PIR test, real-time clock, smart notice).
- `docs/`: Contains the project report and related images.

## Features

- **Smart Lock System**: Keypad-based password authentication with LCD feedback, buzzer alerts, and DC motor actuation to unlock/lock the door.
- **PIR Sensor Integration**: For detecting presence/motion in the staffroom.
- **Real-Time Clock (RTC)**: To provide time-based alerts or scheduling.
- **Smart Notice Board**: To display digital notices.

## How to Use

- The `slock.c` code is written for the LPC214x family of microcontrollers and can be compiled using Keil uVision or a similar ARM toolchain.
- The simulation files can be opened and run using Proteus Design Suite.
