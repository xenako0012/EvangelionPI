# Gochichi (Yan Studio)

> **Cuida tu mascota. Juega con tus amigos.**

Gochichi es un juego web multijugador de mascotas virtuales con una estética retro inspirada en los Tamagotchis de los años 90 (paleta LCD verde retro estilo Game Boy). A diferencia de las experiencias solitarias clásicas, Gochichi introduce un componente social en tiempo real donde puedes visitar las mascotas de tus amigos, cuidarlas conjuntamente y participar en eventos cooperativos con objetivos compartidos.

---

## Características Principales

* **Estética Retro LCD:** Diseño minimalista basado en paleta de colores Game Boy y pixel art.
* **Cuidado Diario:** Alimenta, juega, limpia y pon a dormir a tu mascota controlando sus medidores de hambre, felicidad, energía e higiene.
* **Visitas en Tiempo Real:** Visita las habitaciones de tus amigos en tiempo real, interactúa con sus mascotas y chatea con ellos.
* **Eventos Cooperativos:** Colabora con otros jugadores para alcanzar metas comunes y conseguir recompensas exclusivas.
* **Tienda y Economía:** Gana monedas y adquiere comida, objetos y nuevos huevos.
* **Sistema de Rangos y Perfil:** Sube de nivel, colecciona mascotas evolucionadas y compite en el ranking global.

---

## Tecnologías Utilizadas

* **Frontend:** HTML5, CSS3, JavaScript (Diseño Responsive adaptado para móvil y escritorio).
* **Backend:** Node.js con Express y Socket.IO (para la sincronización en tiempo real de visitas y eventos).
* **Base de Datos:** PostgreSQL.
* **Autenticación:** Correo/contraseña y Google OAuth.
* **Despliegue:** Render (Backend) y Vercel (Frontend).

---

## Mapa de Navegación y Estructura

El flujo de la aplicación está diseñado para ser intuitivo mediante un menú inferior de 5 secciones principales (*Inicio, Tienda, Amigos, Eventos, Perfil*):

```text
Splash -> Inicio de sesión -> Mi mascota
       -> Registro -> Mi mascota
Mi mascota -> Tienda -> Confirmación de compra
           -> Amigos -> Visita en directo
           -> Eventos -> Detalle del evento -> Aportar
           -> Ranking
           -> Perfil -> Ajustes

```

---

## Instalación y Configuración Local

Si deseas clonar y ejecutar este proyecto en tu entorno local, sigue estos pasos:

1. **Clona el repositorio:**
```bash
git clone https://github.com/xenako0012/GochichiPI.git
cd GochichiPI

```


2. **Instala las dependencias (Backend y Frontend según corresponda):**
```bash
npm install

```


3. **Configura las variables de entorno:**
Crea un archivo `.env` en la raíz del proyecto basándote en el archivo de ejemplo e incluye tus credenciales de base de datos (PostgreSQL) y claves de API de Google OAuth.
4. **Inicia el servidor de desarrollo:**
```bash
npm run dev

```



---

## 👥 Autores y Proyecto

* **Proyecto académico / personal:** Gochichi (Yan Studio)
* **Diseño y desarrollo:** Belén Gutiérrez
