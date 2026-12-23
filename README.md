# Medidor de uso del estacionamiento de la FIUNA

> Sistema IoT que mide la ocupación de un estacionamiento y la muestra en una interfaz web.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Lenguaje de Programación Visual | 2025 | 4 personas | ESP32 |

<p align="center">
  <img src="conexionado.png" alt="Conexionado del ESP32 y los sensores ultrasónicos" width="480">
</p>

## Descripción

El sistema detecta el paso de vehículos con dos sensores ultrasónicos ubicados en el acceso y presenta el porcentaje de ocupación en una interfaz web. El orden de activación de los sensores permite distinguir entre entrada y salida.

El prototipo se implementó para un estacionamiento, y la interfaz está preparada para cuatro: Principal, Bozzano, Yuyal y LAR.

## Características principales

- Detección de vehículos con sensores HC-SR04 y máquina de estados para distinguir entradas y salidas.
- Conexión WiFi mediante ESP32.
- Pantalla de selección con la ocupación de cada estacionamiento.
- Vista detallada con cantidad de vehículos, estado y barra de capacidad.
- Registro de accesos en Firebase Realtime Database.

## Arquitectura

```mermaid
flowchart LR
    S1[Sensor de entrada] --> ESP[ESP32]
    S2[Sensor de salida] --> ESP
    ESP -->|API HTTP por WiFi| WEB[Interfaz web]
    WEB -->|Registro de accesos| FB[Firebase]
```

## Tecnologías

| Área | Herramientas |
|---|---|
| Firmware | C++, Arduino, WiFi |
| Interfaz web | HTML, CSS, JavaScript |
| Base de datos | Firebase Realtime Database |
| Hardware | ESP32, sensores ultrasónicos HC-SR04 |

## Estructura del repositorio

```text
medidor-de-uso-del-estacionamiento-de-FIUNA/
├── esp32_parking.ino       Conteo de vehículos y servidor HTTP
├── login.html              Acceso al sistema
├── seleccion.html          Ocupación de los estacionamientos
├── principal.html          Detalle de un estacionamiento
├── conexionado.png
└── imagenes/
```

## Puesta en marcha

1. Completar `WIFI_SSID` y `WIFI_PASS` en `esp32_parking.ino`, y cargarlo al ESP32.
2. Copiar la IP que muestra el monitor serie a `ESP32_HOST` en `seleccion.html` y `principal.html`.
3. Abrir `login.html` en el navegador.

La interfaz consulta la ocupación por HTTP en el endpoint `/state`, con respuestas en formato JSON como `{"1": 3}`.

## Resultados

Prototipo funcional para un estacionamiento, con conteo de entradas y salidas y visualización web de la ocupación.

## Autores

- Victor Gabriel Curiel Gonzalez
- Ximena Lujan Quenhan Riveros
- Hernan Gabriel Espinola Fleitas
- Santiago Elgue

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
