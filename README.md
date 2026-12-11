# Morfeo

Programa de 4 semanas para dejar el celular en las noches de forma gradual. Cada noche guía una rutina relajante basada en evidencia y, semana a semana, reduce el papel del teléfono hasta que duerme fuera del cuarto.

Funciona **sin conexión a internet** y los datos se guardan **solo en el dispositivo**.

## Qué incluye

| Componente | Qué hace |
|---|---|
| Programa por fases | 4 fases de 7 noches, con hora de corte progresiva (30 → 60 → 120 min antes de dormir) |
| Preparación | Lista breve: «No molestar», escala de grises, brillo mínimo |
| Descarga mental | Lista de pendientes de 5 min (en la app y luego en papel) |
| Respiración lenta | Inhalar 4 s / exhalar 6 s, con guía visual y tonos; pantalla negra desde la fase 2 |
| Relajación muscular progresiva | 8 grupos musculares con voz guía o tonos |
| Escaneo corporal | Atención plena guiada, breve |
| Sonidos para dormir | Ruido rosa, ruido marrón, lluvia y música ambiente generados en el teléfono, con temporizador y desvanecimiento |
| Pantalla negra | Oculta todo mientras suena el audio; doble toque para ver los controles |
| Diario matutino | Calidad del sueño, si volviste al celular y cuánto tardaste en dormirte |
| Progreso | Racha, gráfico de 14 noches y sugerencia de repetir una fase si hubo varias recaídas |
| Evidencia | Resumen de estudios, nivel de evidencia, límites y referencias en Vancouver |

Las fases:

1. **Cambiar el contenido**: sin redes, chats ni juegos 30 min antes de dormir; solo la rutina.
2. **Pantalla mínima**: 60 min sin redes; ejercicios con la pantalla en negro.
3. **Solo audio**: 2 h sin redes; el celular solo pone sonido, lejos de la cama.
4. **Fuera del cuarto**: el celular se carga fuera; la rutina se hace de memoria.

La base científica de cada componente está en [`docs/EVIDENCIA.md`](docs/EVIDENCIA.md).

## Instalar el APK

1. Abre la pestaña **Releases** del repositorio y descarga `Morfeo.apk` de la versión más reciente. (También queda como artefacto **Morfeo-apk** en cada ejecución de **Actions**.)
2. En el teléfono, abre `Morfeo.apk`. Android te pedirá permitir la instalación desde esa fuente (Chrome o el gestor de archivos).

Para publicar una versión nueva, crea un **Release** en GitHub (pestaña Releases → «Draft a new release», etiqueta `v1.1`, etc.). El workflow compila el APK y lo adjunta automáticamente.

> El APK es de depuración (firmado con la clave de depuración de Android). Sirve para uso personal; para publicarlo en Google Play hace falta una firma de lanzamiento.

## Probar sin instalar

Abre `web/index.html` en Chrome del celular o del computador. Todo funciona igual, salvo que la voz guía depende del navegador.

## Estructura

```
web/index.html          App completa (HTML, CSS y JS en un solo archivo, sin dependencias)
android/                Proyecto Android: WebView que carga web/ como assets
  app/src/main/java/…   MainActivity: pantalla encendida y voz guía nativa (TextToSpeech)
.github/workflows/      Compilación automática del APK en GitHub Actions
docs/EVIDENCIA.md       Evidencia y referencias
```

## Compilar localmente (opcional)

Requisitos: JDK 17, Android SDK (plataforma 34) y Gradle 8.7 o superior.

```bash
cd android
gradle assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

## Privacidad

- No pide permiso de Internet ni envía datos.
- El progreso se guarda en el almacenamiento local de la app. Desde **Ajustes** se puede copiar o borrar.

## Aviso

Morfeo es una herramienta de hábitos, no un tratamiento médico. Si te cuesta dormir casi todas las noches desde hace semanas, consulta a un profesional de la salud. La primera línea recomendada para el insomnio crónico es la terapia cognitivo-conductual para el insomnio (TCC-I).
