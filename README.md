# Trabajo práctico - Países del Mundo

## Alumno
Benjamin Gonzalez

## Materia
Introducción a JavaScript

## Institución
UNTREF


## Descripción

En este trabajo práctico se utiliza la API de Rest Countries para obtener información sobre los países del mundo.

Se trabajó con fetch y manejo de datos en formato JSON para mostrar y manipular información en JavaScript.


## Funcionalidades

### Parte 1
- Se obtiene la lista de todos los países
- Se muestra el total de países
- Se lista el nombre común de cada país
- Se muestra la lista numerada
- Se calcula la población total de todos los países
- Se utiliza `toLocaleString()` para formatear los números

### Parte 2
- Se obtienen los países de la región América
- Se muestra el total
- Se ordenan los países por:
  - Nombre (A-Z)
  - Nombre (Z-A)
  - Subregión
  - Población (menor a mayor)
  - Población (mayor a menor)

### Parte 3
- Se filtran los países del Caribe a partir de la lista de América
- El filtrado se realiza manualmente usando la propiedad `subregion`


## Tecnologías usadas

- HTML
- JavaScript
- API Rest Countries


## Cómo ejecutar

1. Descargar el archivo `index.html`
2. Abrirlo en el navegador


## Notas

Se trabajó con una sola vista donde se pueden aplicar distintos filtros y ordenamientos mediante botones, reutilizando los datos obtenidos de la API.
