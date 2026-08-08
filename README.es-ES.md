

# ACTUALIZACIÓN 2019

Si está utilizando Cube 6.4.4 (junio de 2018) o una versión posterior (y posiblemente una ligeramente anterior) ¡NO NECESITA ESTO! Ejecute un script que se vea así:

<pre>CONVERTMAT FROM="filename.MAT" TO="filename.omx" FORMAT=OMX COMPRESSION=0</pre>

# Convertidor de Cube 64 a OMX

Este convertidor se basa en gran medida en el código de Billy y Elizabeth en https://github.com/osPlanning/cube2omx con cambios para:

* 64 bits
* MS Visual C++ 2013

## Cambios importantes

Empaquetado Cube.io: el método de empaquetado utilizado en el código original no funciona en MSVC++.

## Requisitos
Bibliotecas dinámicas (dlls) de 64 bits de HDF5
