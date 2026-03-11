
# Alura Store: Análisis de Rendimiento y Decisión Estratégica

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)

##  Acerca del Proyecto
Este proyecto de Data Science fue desarrollado para ayudar a la dirección de **Alura Store** (Sr. Juan) a tomar una decisión crítica de negocio: **¿Qué tienda de la cadena se debe vender para financiar un nuevo emprendimiento?**

Para resolver este problema, realicé un análisis exhaustivo de los datos de ventas, rendimiento logístico y reseñas de clientes de las 4 sucursales actuales, identificando la tienda con menor eficiencia operativa.

##  Tecnologías Utilizadas
* **Lenguaje:** Python
* **Manipulación de Datos:** Pandas
* **Visualización:** Matplotlib y Seaborn
* **Entorno de Desarrollo:** Google Colab / Jupyter Notebook

##  Estructura del Análisis
El proyecto sigue un flujo de trabajo estructurado para extraer *insights* de valor a partir de los datos crudos (archivos `.csv`):

1. **Consolidación de Datos:** Unificación de las 4 bases de datos de las sucursales en un único DataFrame.
2. **Análisis de Facturación:** Cálculo de los ingresos totales generados por cada tienda.
3. **Rendimiento de Inventario:** * Identificación del volumen de ventas por categoría.
   * Extracción de los productos más y menos vendidos por sucursal.
4. **Experiencia del Cliente:** Evaluación de la calificación promedio otorgada por los compradores.
5. **Eficiencia Logística:** Cálculo del costo promedio de envío por tienda.
6. **[Extra] Análisis Geográfico:** Mapeo de la distribución de las ventas utilizando coordenadas de latitud y longitud.

##  Conclusiones Clave y Recomendación
Tras procesar la información y generar las visualizaciones correspondientes, la recomendación estratégica fue **vender la Tienda 4**. 

**Hallazgos principales:**
* A pesar de procesar exactamente el mismo volumen de ventas (25%) que las demás tiendas, la **Tienda 4 genera los ingresos más bajos** de toda la cadena (casi 112 millones por debajo del líder).
* Su calificación de satisfacción del cliente (3.99) se encuentra por debajo del estándar esperado.
* Al liquidar este activo de bajo rendimiento, la empresa puede liberar el capital necesario para su nuevo proyecto sin sacrificar a las sucursales más rentables (Tiendas 1, 2 y 3).

##  Cómo ejecutar el proyecto
Si deseas replicar este análisis en tu entorno local:

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/alura-store-analysis.git](https://github.com/tu-usuario/alura-store-analysis.git)


2.Asegúrate de tener instaladas las dependencias necesarias:

pip install pandas matplotlib seaborn


3.Abre el archivo .ipynb en Google Colab o Jupyter Notebook y ejecuta las celdas secuencialmente. Los datos se descargan automáticamente desde sus URLs de origen.


Autor: GianMarco
