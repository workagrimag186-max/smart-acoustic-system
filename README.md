# Smart Acoustic Monitoring System

## Overview
A TinyML-based acoustic monitoring system using Arduino Uno and Edge Impulse for real-time speech/noise classification.

---

## Features
- Real-time sound classification
- TinyML inference on Arduino
- MFCC audio preprocessing
- CNN-based sound recognition
- Edge AI deployment

---

## Hardware Components
- Arduino Uno
- Microphone Sensor
- Breadboard
- Jumper Wires
- LEDs/Buzzer

---

## Software Used
- Arduino IDE
- Edge Impulse
- Embedded C++

---

## Machine Learning Pipeline

Audio Input
→ MFCC Feature Extraction
→ CNN Classifier
→ Speech/Noise Prediction

---

## Model Details

- Accuracy: 99.3%
- Classes:
  - Speech
  - Noise
- Deployment: EON Compiler

---

## Folder Structure

```text
smart-acoustic-system/
│
├── arduino_code/
├── model/
├── images/
├── docs/
└── README.md
```

---

## Future Improvements
- ESP32 deployment
- Cloud dashboard
- Multi-class audio recognition
- Mobile app integration

---

## Author
Agrima Gupta