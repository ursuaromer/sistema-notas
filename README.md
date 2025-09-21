# Estructura del Proyecto

Este documento describe la estructura de directorios y archivos del proyecto `mi_proyecto/`, diseñado para una aplicación Flask.

## Estructura de Directorios

```plaintext
mi_proyecto/
│
├── app/                     # Carpeta principal de la aplicación
│   ├── __init__.py          # Inicializa la app Flask y configura extensiones
│   ├── routes/              # Rutas (endpoints) de la aplicación
│   │   ├── __init__.py      # Inicializa el módulo de rutas
│   │   ├── main.py          # Rutas principales (ej. home, about)
│   │   ├── auth.py          # Rutas para autenticación (login, logout, etc.)
│   │   └── api.py           # Rutas para APIs RESTful (si aplica)
│   ├── models/              # Modelos de datos (para bases de datos)
│   │   ├── __init__.py      # Inicializa el módulo de modelos
│   │   └── user.py          # Modelo de usuario (ejemplo)
│   ├── templates/           # Plantillas HTML (para renderizado)
│   │   ├── base.html        # Plantilla base (layout general)
│   │   ├── index.html       # Página principal
│   │   └── login.html       # Página de login
│   ├── static/              # Archivos estáticos (CSS, JS, imágenes)
│   │   ├── css/             # Archivos CSS
│   │   │   └── style.css    # Estilos de la aplicación
│   │   ├── js/              # Archivos JavaScript
│   │   │   └── script.js    # Scripts de la aplicación
│   │   └── img/             # Imágenes
│   ├── utils/               # Funciones y utilidades reutilizables
│   │   ├── __init__.py      # Inicializa el módulo de utilidades
│   │   └── helpers.py       # Funciones auxiliares
│   └── config.py            # Configuraciones de la app (DB, claves, etc.)
│
├── tests/                   # Pruebas unitarias e integrales
│   ├── __init__.py          # Inicializa el módulo de pruebas
│   └── test_routes.py       # Pruebas para las rutas
│
├── venv/                    # Entorno virtual (no versionado)
│
├── run.py                   # Script para ejecutar la aplicación
├── requirements.txt         # Dependencias del proyecto
├── .env                     # Variables de entorno (no versionado)
├── .gitignore               # Archivos/carpetas a ignorar por Git
└── README.md                # Documentación del proyecto
```

## Descripción de Componentes

- **`app/`**: Contiene el código principal de la aplicación Flask.
  - `__init__.py`: Configura la aplicación Flask y sus extensiones.
  - `routes/`: Define los endpoints de la aplicación.
    - `main.py`: Rutas principales como la página de inicio y acerca de.
    - `auth.py`: Rutas relacionadas con autenticación (login, logout, etc.).
    - `api.py`: Rutas para APIs RESTful, si se implementan.
  - `models/`: Modelos de datos para interactuar con la base de datos.
    - `user.py`: Ejemplo de modelo para usuarios.
  - `templates/`: Plantillas HTML para renderizado de páginas.
    - `base.html`: Plantilla base con el layout general.
    - `index.html`: Página principal de la aplicación.
    - `login.html`: Página para el formulario de login.
  - `static/`: Archivos estáticos como CSS, JavaScript e imágenes.
    - `css/style.css`: Estilos de la aplicación.
    - `js/script.js`: Scripts para funcionalidad del frontend.
    - `img/`: Carpeta para imágenes.
  - `utils/`: Funciones y utilidades reutilizables.
    - `helpers.py`: Funciones auxiliares para la lógica de la aplicación.
  - `config.py`: Configuraciones como conexión a la base de datos y claves secretas.

- **`tests/`**: Contiene pruebas unitarias e integrales.
  - `test_routes.py`: Pruebas para verificar el funcionamiento de las rutas.

- **`venv/`**: Entorno virtual para dependencias (no incluido en el control de versiones).

- **`run.py`**: Script principal para ejecutar la aplicación Flask.

- **`requirements.txt`**: Lista de dependencias necesarias para el proyecto.

- **`.env`**: Archivo con variables de entorno (no versionado).

- **`.gitignore`**: Especifica archivos y carpetas a ignorar por Git.

- **`README.md`**: Documentación del proyecto, incluyendo esta descripción.