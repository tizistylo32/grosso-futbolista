[CODIGO FUT.txt](https://github.com/user-attachments/files/36238356/CODIGO.FUT.txt)

#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

char cmd = 0;
int speedMotor = 255;

const int Motor1A = 19;   // MOTOR_IZQ
const int Motor1B = 22;
const int Motor2C = 18;   // MOTOR_DER
const int Motor2D = 21;
const int velDer = 23; 
const int velIzq = 16;


// Canales PWM para ESP32 (uno por cada pin de dirección) 
const int pwmChannel_Motor1A = 0;   // MOTOR_IZQ
const int pwmChannel_Motor1B = 1;
const int pwmChannel_Motor2C = 2;   // MOTOR_DER
const int pwmChannel_Motor2D = 3;



const int pwmFreq = 5000;  // Frecuencia PWM en Hz
const int pwmResolution = 8; // Resolución PWM (0-255)

void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32_Robot"); // Nombre del dispositivo Bluetooth
  Serial.println("Bluetooth iniciado, esperando conexión...");

  // Configurar pines como salida
  pinMode(Motor1A, OUTPUT);
  pinMode(Motor1B, OUTPUT);
  pinMode(Motor2C, OUTPUT);
  pinMode(Motor2D, OUTPUT);

  // Configurar PWM en cada pin de dirección
  ledcSetup(pwmChannel_Motor1A, pwmFreq, pwmResolution);
  ledcAttachPin(Motor1A, pwmChannel_Motor1A);

  ledcSetup(pwmChannel_Motor1B, pwmFreq, pwmResolution);
  ledcAttachPin(Motor1B, pwmChannel_Motor1B);

  ledcSetup(pwmChannel_Motor2C, pwmFreq, pwmResolution);
  ledcAttachPin(Motor2C, pwmChannel_Motor2C);

  ledcSetup(pwmChannel_Motor2D, pwmFreq, pwmResolution);
  ledcAttachPin(Motor2D, pwmChannel_Motor2D);

  stopCar();
}

void loop() {
  if (SerialBT.available()) {
    cmd = SerialBT.read();
    Serial.print("Comando recibido: ");
    Serial.println(cmd);

    switch (cmd) {
      case 'F': moveForward(); break;
      case 'B': moveBackward(); break;
      case 'L': turnLeft(); break;
      case 'R': turnRight(); break;
      case 'S': stopCar(); break;

      case 'G': turnLeft(); break;
      case 'I': turnRight(); break;
      case 'H': turnLeft(); break;
      case 'J': turnRight(); break;

      case '0': setSpeed(120); break;
      case '1': setSpeed(130); break;
      case '2': setSpeed(140); break;
      case '3': setSpeed(150); break;
      case '4': setSpeed(160); break;
      case '5': setSpeed(170); break;
      case '6': setSpeed(180); break;
      case '7': setSpeed(190); break;
      case '8': setSpeed(200); break;
      case '9': setSpeed(255); break;
    }
  }
}

// Función para actualizar velocidad
void setSpeed(int speed) {
  ledcWrite(velDer, speed);
  ledcWrite(velIzq, speed);
  stopCar(); // Para evitar inconsistencias, detiene el motor al cambiar velocidad
}

// --- Funciones de control ---
void stopCar() {
  ledcWrite(pwmChannel_Motor1A, LOW);
  ledcWrite(pwmChannel_Motor1B, LOW);
  ledcWrite(pwmChannel_Motor2C, LOW);
  ledcWrite(pwmChannel_Motor2D, LOW);
}

void moveForward() {
  ledcWrite(pwmChannel_Motor1A, HIGH);
  ledcWrite(pwmChannel_Motor1B, LOW);
  ledcWrite(pwmChannel_Motor2C, HIGH);
  ledcWrite(pwmChannel_Motor2D, LOW);
}

void moveBackward() {
  ledcWrite(pwmChannel_Motor1B, HIGH);
  ledcWrite(pwmChannel_Motor1A, LOW);
  ledcWrite(pwmChannel_Motor2D, HIGH);
  ledcWrite(pwmChannel_Motor2C, LOW);
}

void turnRight() {
  ledcWrite(pwmChannel_Motor1A, HIGH);
  ledcWrite(pwmChannel_Motor1B, LOW);
  ledcWrite(pwmChannel_Motor2D, HIGH);
  ledcWrite(pwmChannel_Motor2C, LOW);
}

void turnLeft() {
  ledcWrite(pwmChannel_Motor1B, HIGH);
  ledcWrite(pwmChannel_Motor1A, LOW);
  ledcWrite(pwmChannel_Motor2C, HIGH);
  ledcWrite(pwmChannel_Motor2D, LOW);
}
