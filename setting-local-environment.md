Una parte que puede ser muy útil en nuestro que hacer diario es tener configurado nuestro entorno local de desarrollo. Esto puede ayudar a nuestra productividad e incluso estado de animo, puesto que hay mas chances de que las cosas funcionen sin tantas idas y vueltas en producción. 

## Diferentes formas de trabajar (The good, The bad and the ugly)

Se pueden utilizar diferentes formas, desde instalar todo en la compu de forma nativa (the bad), entornos virtuales o vms preparadas, tales como vagrant (the ugly);  como tambien se puede optar por usar docker (the good). 

Cada forma debe adaptarse a nuestras necesidades y la elección debe ser una combinación de comodidad y eficiencia.

### Instalación nativa en la compu
* Python

Esta es la opción menos recomendada, sobre todo si se va a trabajar con python. En python ocurre que hay dif versiones productivas desde la 3.6 en adelante y el problema de instalar y trabajar de forma local es que se pueden mezclar con las librerias que vienen en el sistema en python2. Esto termina ocasionando que no se pueda trackear que librerias seusan en cada proyecto (pip freeze). 

* Spark 
En el caso de spark con api de scala esto puede ser una opoción mediante el uso de sdk. Sdk es algo como un gestor de librerias de la familia Java, en la cual puedes instalar desde la terminal las librerias que desees, en las diferenes versiones y modificarlas entre ellas.

Para comenzar nos dirigimos a la pagina de [sdk](https://sdkman.io/install) y seguimos los pasos de instalación según nuestro sistema operativo. Una vez instalado podemos verificar la ayuda que despliega la aplicación

```
$ sdk help
```
Acá se puede ver que la estructura de los comandos son `sdk <command> [candidate] [version]`

```
$ sdk scala list
```
A continuación tenemos la siguiente salida del comando, el cual nos indica que versiones estan instaladas y cuales en uso

TODO

De igual forma, si queremos instalar spark en cualquier versión se puede mediante el comando `sdk install spark 2.3.0` que es la version de spark en el cluster master-01 de datascience

TODO

Pero esto no termina acá. Para correr spark con la api de scala habría que instalar su versión correspondiente. Las siguientes son un ejemplo para spark 3.0. Las versiones pueden consultarse.

### Versiones

| servicio       | version |
|----------------|---------|
| Spark          | 3.0.0   |
| Scala          | 2.12    |
| java           | -       |


### Virtualizar aplicaciones de python

Python dispone de diferentes paquetes para [virtualizar](https://docs.python.org/3/glossary.html#term-virtual-environment) . Esta herramienta es *venv* que debe instalarse mediante pip o en sistemas linux basados en debian.

```
$ sudo apt install python3-venv
```
Luego podemos crear nuestro entorno virtual, como indica la [docu](https://docs.python.org/3/library/venv.html#module-venv) de python.

```
$ python3 -m venv venv
```
Esto creara un entorno llamado venv (es común utilizar este nombre) desde el cual podemos instalar las herramientas que requieran de python. Esto se sugiere hacer para cada proyecto, de esa forma las aplicaciones se mantienen sin problemas de compatibilidad entre otras cosas.

Esto es util si se quiere trabajar con pyspark, airflow..(completar)

### Ejemplo: Instalando airflow de forma local

En estos ejemplos nos basamos en la [docu de airflow](https://airflow.apache.org/docs/apache-airflow/1.10.14/installation.html#getting-airflow) y asumiendo un sistema linux/debian.

Creamos un directorio donde se almacenara airflow y sus archivos de configuración.

``` 
$ mkdir airflow-venv
```
Luego instalamos un entorno virtual dentro el cual tendrá el runtime de python3, en mi caso 3.8

``` 
airflow-venv $ python3 -m venv venv
```
Siguiendo los pasos que se indican y reemplazando *python* por *venv/bin/python* que es el que apunta a nuestro entorno virtual, instalamos  airflow mediante:

```
airflow-venv $ venv/bin/pip install "apache-airflow[postgres,google]==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```


### Docker

Docker puede sonar extraño en un inicio sobre todo porque es una herramienta que en ambientes productivos conteineriza todos los servicios. Pero al ser ligero y facil de usar permite que podamos utilizarlos en nuestras computadoras o en una raspberry pi, sin afectar el rendimiento de forma notoria (las raspi puede que si). 

Docker es sumamente recomendado para desarrollar aplicaciones puesto que de esa forma es mas sencillo el paso a producción, sobre todo si tenemos la posibilidad de contar con docker en el ambiente productivo. 

La curva de aprendizaje de docker puede ser alta en un inicio pero sobre todo porque son muchos coneptos nuevos y es a través de linea de comando (CLI). No obstante, luego de practicar algo, sobre todo mirar repositorios, copiar codigo y testear; pasa a ser una opcion muy recomendada.

## Recomendaciones

Un entorno local dockerizado o virtualizado (en caso de app en python) puede ser una buena opción para trabajar de forma local, sobre todo cuando se requieren probar workflows que incluyan bases de datos o aplicaciones mas complejas. Esto es necesario, tanto para aumentar nuestra productivdad como para ahorrar costos en cloud.

Se podria recomendar instalar spark/java con sdk y virtualizar o dockerizar el resto de servicios.