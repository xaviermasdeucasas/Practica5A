# PRACTICA 5A: Buses de comunicación I - Escáner del Bus I2C

[cite_start]Este repositorio contiene la resolución y documentación de la **Práctica 5A** de la asignatura[cite: 3]. [cite_start]El objetivo principal es comprender el funcionamiento de los buses como sistemas de comunicación entre periféricos (internos o externos al procesador) enfocándonos en el bus **I2C**[cite: 4, 5, 6].

## 🛠️ Descripción del Proyecto

[cite_start]El proyecto consiste en la implementación de un **Escáner de bus I2C** utilizando un microcontrolador **ESP32** que actúa como maestro[cite: 113, 161]. [cite_start]El programa realiza un barrido síncrono por software interrogando secuencialmente cada una de las direcciones posibles del bus para detectar qué periféricos esclavos físicos están conectados y operativos en el sistema[cite: 113, 117, 197].

### Características del Bus I2C
[cite_start]El estándar I2C (desarrollado por Philips en 1982) destaca por su arquitectura síncrona de tipo maestro-esclavo y por requerir únicamente **dos cables** para su funcionamiento[cite: 90, 92, 113, 117]:
* [cite_start]**SDA (Serial Data):** Línea dedicada al envío bidireccional de datos útil en formato de tramas (dirección de 7 bits + bit R/W + bits de validación ACK/NACK + bytes de datos)[cite: 92, 125, 127, 128, 129, 130, 140].
* [cite_start]**SCL (Serial Clock):** Línea encargada de la señal de reloj proporcionada de forma centralizada por el maestro para mantener sincronizados a todos los dispositivos[cite: 92, 117, 134].

## 🔌 Conexión de Pines (Pinout por defecto en ESP32)

[cite_start]Todos los periféricos esclavos que se deseen rastrear en esta práctica deben conectarse en paralelo a las líneas compartidas del bus nativo del ESP32[cite: 109, 166]:

| Componente / Dispositivo I2C | Pin del Periférico | Pin del ESP32 | Tipo de Línea |
| :--- | :--- | :--- | :--- |
| **Línea de Datos (Común)** | SDA | **GPIO 21** | [cite_start]Transmisión de datos de la trama [cite: 166] |
| **Línea de Reloj (Común)** | SCL | **GPIO 22** | [cite_start]Reloj de sincronización (Clock) [cite: 166] |
| **Alimentación** | GND | GND | [cite_start]Tierra de referencia común [cite: 166] |
| **Alimentación** | VCC / VDD | 3.3V o 5V | [cite_start]Alimentación eléctrica independiente [cite: 166] |

[cite_start]*Nota: El protocolo prevé el uso de resistencias de Pull-UP a Vcc en las líneas SDA y SCL para asegurar flancos de subida rápidos y permitir mayores velocidades/distancias de transmisión[cite: 119, 122, 123].*

## 💻 Configuración de PlatformIO (`platformio.ini`)

El entorno de desarrollo utilizado es **PlatformIO** sobre Visual Studio Code. [cite_start]Al utilizar únicamente las librerías nativas de Arduino fijadas para el ESP32 (`Wire.h`), el archivo de configuración queda estructurado de la siguiente manera[cite: 120, 180]:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200