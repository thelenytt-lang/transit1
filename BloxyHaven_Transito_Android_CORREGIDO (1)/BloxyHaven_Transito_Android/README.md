# BloxyHaven Tránsito para Android

Proyecto Android Studio (WebView) para abrir el sitio existente:
https://movilidadenlinea.byethost22.com/

## Qué incluye
- Reutiliza el inicio de sesión web existente para administradores y agentes.
- Mantiene cookies y sesión durante el uso de la app.
- Permite JavaScript, almacenamiento web y selector de evidencias.
- Solicita permisos de cámara y micrófono solo cuando la página los solicita.
- Mantiene la navegación dentro del dominio de BloxyHaven; otros enlaces se abren fuera de la app.
- Muestra una opción para reintentar si el servidor no responde.

## Compilar en GitHub Actions
El repositorio incluye `.github/workflows/android.yml`. El flujo detecta el proyecto aunque esté en la carpeta `BloxyHaven_Transito_Android` o directamente en la raíz, instala Java 17, Gradle 8.9 y Android SDK 35, y genera el APK.

En GitHub abre **Actions**, selecciona **Crear APK de BloxyHaven Transito** y pulsa **Run workflow**. Al finalizar, descarga el artefacto **BloxyHaven-Transito-APK**.

El proyecto no incluye `gradlew`; por eso el flujo instala y ejecuta Gradle directamente. Si prefieres usar Android Studio, abre esta carpeta con **File > Open** y deja que Android Studio configure Gradle.

## Salida del APK
`app/build/outputs/apk/debug/app-debug.apk`

Este APK debug es para pruebas. Para distribuir la app ampliamente, crea un APK firmado desde Android Studio (**Build > Generate Signed Bundle / APK**).

## Importante
Esta es una primera versión tipo WebView: los formularios, reglas y datos siguen dependiendo del servidor web. No funciona sin conexión. Prueba en un dispositivo Android real el inicio de sesión, la cámara y la carga de evidencias antes de distribuirla.

## Seguridad del servidor
No subas credenciales de base de datos, contraseñas, archivos `config.php` del servidor ni copias de datos de usuarios al repositorio. Si una contraseña de base de datos se compartió en un ZIP, cámbiala en el panel del hosting y actualiza la configuración del servidor.
