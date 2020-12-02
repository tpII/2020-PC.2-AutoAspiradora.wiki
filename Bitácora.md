En este archivo se listan los distintos eventos y tareas realizadas durante el proyecto.

***

### 12/10/2020
Se levantó un servidor con Node.js, que permite visualizar la interfaz web creada por el grupo anterior del proyecto.

### 13/10/2020
Se creó un proyecto en plataforma Tinkercad de Autodesk, y se agregaron los diferentes componentes del vehículo, para simularlos.

### 20/10/2020
Se continuó con el proyecto en Thinkercad, creando un circuito simple con algunos de los componentes del robot (Sensor ultrasonico, una rueda con encoder y servomotor) modelando al mismo para simular su comportamiento.

### 22/10/2020
Se modifico la interfaz de la pagina web del control del robot. Se agrego bootstrap, se puso un d-pad, switches para automatico y aspirado, y un mapa de ejemplo.

### 25/10/2020
Se realizó el informe de avance, para entregarlo el dia 26/10/2020.

### 3/11/2020
Se comenzaron a implementar hilos con Pthread para simular los sensores.

### 10/11/2020
Se comenzó a programar la maquina de estados que controlará el comportamiento del robot en modo automático.

### 17/11/2020 
#### Rama desarrolloMEF
Se trabajo con la simulacion del funcionamiento del robot con los threads. Se logro llegar a algo funcional, aunque todavia falta pulir.

#### Rama comunicacion_simulacion_servidor
Se creo un archivo y su correspondiente cabecera, que permiten crear una conexión, como cliente, con el servidor Node.js y enviarle los datos por HTTP. Se utilizó la librería CURL para C, para instalarla en Ubuntu se utilizó el siguiente comando:
```console
$ sudo apt install libcurl4-openssl-dev
```

### 23/11/2020
Se mergaron las ramas _comunicacion_simulacion_servidor_ y _desarrolloMef_ con en la _rama entrega_2_.   
Se continuó desarrrollando la estructura de Grafo que utilzará hacer el mapa de la habitación en la que se mueva el robot.

### 27/11/2020 - 1/12/2020
Se continua trabajando en el mapeo de la habitacion utilizando un algoritmo recursivo para crear el grafo.

### 2/12/2020
Se continuó con el mapeo de la habitación. Se llegó a un algoritmo funcional.