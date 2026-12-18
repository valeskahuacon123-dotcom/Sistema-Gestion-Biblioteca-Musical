
# MusicManager
### Sistema de Gestión de Biblioteca Musical en Java

## Integrantes

- Emily Moreta
- Leah Tomalá
- Valeska Zambrano

## ¿De qué trata el proyecto?

MusicManager es una propuesta de aplicación desarrollada en Java para organizar una biblioteca musical. La idea nace de algo sencillo: cuando tenemos muchas canciones y álbumes, puede ser difícil encontrar una canción, recordar sus datos o mantener toda la información en orden.

Para evitar ese problema, el sistema permitirá guardar los datos de canciones y álbumes en un solo lugar. El usuario podrá revisar la información registrada y realizar cambios cuando lo necesite. La aplicación tendrá un menú de opciones para que su uso sea fácil y no se necesiten conocimientos avanzados de informática.

## Contexto del problema

La música forma parte de las actividades de muchas personas y, con el tiempo, una colección puede llegar a tener una gran cantidad de canciones y álbumes. Si los datos se anotan en diferentes lugares o no se guardan de forma organizada, encontrar una canción específica o corregir su información puede tomar más tiempo.

También puede ocurrir que algunos datos se repitan, se escriban de manera incorrecta o se pierdan. Por eso, consideramos útil crear un programa que ayude a mantener la colección ordenada y permita administrar sus registros de una manera más práctica.

MusicManager busca dar una solución a esta situación mediante una aplicación de consola en Java. Su propósito es facilitar el registro, la búsqueda, la consulta, la edición y la eliminación de canciones y álbumes.

## Análisis de requerimientos

### Requerimientos funcionales

El sistema deberá permitir realizar las siguientes acciones:

- Registrar canciones con su título, artista, álbum, género, duración y año de lanzamiento.
- Mostrar la lista de canciones que se encuentren guardadas.
- Buscar una canción por su título o por el nombre del artista.
- Editar los datos de una canción cuando sea necesario.
- Eliminar una canción de la biblioteca.
- Registrar álbumes con su título, artista, género y año de lanzamiento.
- Consultar los álbumes que estén registrados.
- Buscar un álbum por su título o por el nombre del artista.
- Modificar la información de un álbum.
- Eliminar un álbum de la biblioteca.
- Mostrar un menú principal para escoger qué acción realizar.
- Cerrar el programa cuando el usuario seleccione la opción de salir.

### Requerimientos no funcionales

Para que la aplicación sea sencilla y funcione correctamente, se tomarán en cuenta estos aspectos:

- **Facilidad de uso:** las opciones del menú deberán ser claras y fáciles de entender.
- **Validación de datos:** el programa deberá revisar la información ingresada y evitar que los campos importantes queden vacíos.
- **Organización del código:** se utilizarán clases y objetos de Java para mantener el programa ordenado.
- **Funcionamiento:** las opciones deberán responder correctamente a las acciones que el usuario seleccione.
- **Mantenimiento:** el código deberá estar organizado para que sea más sencillo corregir errores o agregar nuevas funciones.
- **Compatibilidad:** el programa podrá ejecutarse en equipos que tengan instalada una versión compatible de Java.

## Diagrama de flujo de la aplicación

El diagrama muestra el recorrido general que seguirá el usuario al utilizar MusicManager. Primero se presenta el menú principal; después, el usuario escoge si desea trabajar con canciones o álbumes. Según su elección, podrá realizar una operación y luego regresar al menú para continuar o salir del programa.

![Diagrama de flujo de MusicManager](diagrama_flujo_biblioteca_musical.png)

---

*Este documento describe la idea inicial y las funciones que se espera desarrollar en el proyecto. Durante la programación se podrán realizar ajustes según las necesidades que vayan apareciendo.*
