# Sistema Control de Inventario PHP

## 1. Descripción general

Sistema web desarrollado en PHP para la gestión de inventario. Permite administrar
categorías, productos, usuarios y movimientos de stock.

## 2. Funcionalidades principales

- Inicio de sesión de usuarios registrados.
- Gestión de categorías de productos.
- Gestión de productos del inventario.
- Gestión de usuarios del sistema.
- Control de stock mediante entradas y salidas.
- Búsqueda y paginación de registros.

## 3. Tecnologías utilizadas

- PHP
- MySQL / MariaDB
- HTML5, CSS3, JavaScript, AJAX
- XAMPP para Windows
- Git / GitHub

## 4. Instalación local en Windows

1. Clonar el repositorio:
```bash
   git clone https://github.com/TU_USUARIO/sistema-control-inventario-php.git
```
2. Copiar la carpeta a `C:\xampp\htdocs\sistema-control-inventario`
3. Iniciar Apache y MySQL desde XAMPP Control Panel.
4. Abrir phpMyAdmin en `http://localhost/phpmyadmin`
5. Crear la base de datos e importar `BD\simple_stock.sql`
6. Abrir el sistema en `http://localhost/sistema-control-inventario/login.php`

## 5. Configuración de base de datos

Revisar `config\db.php` con estos parámetros locales:
- DB_HOST: localhost
- DB_USER: root
- DB_PASS: (vacío)
- DB_NAME: simple_stock