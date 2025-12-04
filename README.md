# Arduino Based Automated Water Dispenser

This project is an Arduino-powered automated water dispenser designed to provide touch-free water dispensing using sensors for hygiene and convenience.

## Features

- Touchless operation using an IR/ultrasonic sensor
- Automatic water flow control via a relay and solenoid valve
- Energy efficient and easy to assemble
- Customizable for different container sizes

## Hardware Required

- Arduino Uno (or compatible)
- Ultrasonic sensor (HC-SR04) or IR proximity sensor
- Relay module (for controlling the solenoid valve)
- Solenoid valve (12V recommended)
- Water pump (optional, for dispensing water)
- Jumper wires
- Breadboard
- Power supply (for Arduino and pump/valve)
- Tubing and container (for water dispensing)

## Circuit Diagram

> Provide a circuit diagram image here (upload as `circuit.png` or similar).

## How It Works

1. The sensor detects the presence of an object (e.g., a hand or cup) near the dispenser.
2. Arduino reads the sensor input.
3. If the sensor is triggered, the Arduino sends a signal to the relay, opening the solenoid valve.
4. Water is dispensed as long as the sensor is triggered.
5. Once the object is removed, the water flow stops.

## Sample Arduino Code

```cpp
#define SENSOR_PIN 2        // Digital pin connected to sensor
#define RELAY_PIN 3         // Digital pin connected to relay

void setup() {
  pinMode(SENSOR_PIN, INPUT);
  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, LOW); // Relay OFF by default
}

void loop() {
  int sensorState = digitalRead(SENSOR_PIN);
  if (sensorState == HIGH) {      // Object detected
    digitalWrite(RELAY_PIN, HIGH); // Activate relay (dispense water)
  } else {
    digitalWrite(RELAY_PIN, LOW);  // Deactivate relay (stop water)
  }
  delay(100); // Short delay to avoid rapid switching
}
```

> Adjust pin numbers and logic per your sensor type and setup.

## Installation and Setup

1. Connect the hardware as per the diagram.
2. Upload the code to the Arduino board using the Arduino IDE.
3. Power up the system.

## Customization

- Use different sensors for triggering (e.g., PIR, capacitive touch).
- Add a timer to prevent continuous dispensing.
- Implement an LCD screen to display status.

## Troubleshooting

- **No water dispensed:** Check wiring and power supply.
- **Water flows continuously:** Ensure sensor sensitivity and code logic.
- **Arduino not detected:** Reinstall drivers and check cable.

## License

This project is open-source under the MIT License.

---

*Feel free to modify and improve this project.*
