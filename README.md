# Cabañas Los Arrayanes – Asistente de reservas con n8n

Trabajo práctico integrador del Módulo 4 del posgrado en Gestión Estratégica de IA y Automatización Empresarial (UCEMA) – **Grupo 7**.

Asistente por Telegram para un complejo de cabañas (caso ficticio). Responde consultas frecuentes, cotiza estadías con disponibilidad y precio total, registra pre-reservas y le pide aprobación al dueño con botones. Usa **n8n**, **Google Sheets** como base de datos y **Claude (Anthropic)** para clasificar y redactar.

> Todos los datos (cabañas, tarifas, políticas, huéspedes y cuenta bancaria) son ficticios.

## Demo

Recorrido completo de la prueba real del 14/12/2026 (2:50, narrado y con subtítulos): consulta → cotización → pre-reserva → aprobación del dueño → seña con comprobante → reserva confirmada, más un caso de fechas ocupadas, una derivación al dueño, el manejo de errores y el resumen diario.

https://github.com/user-attachments/assets/e5ca1fc7-cc7b-4a38-8c9b-ca0828305d0d

## Workflows

| Archivo | Qué hace | Disparador |
|---|---|---|
| `Arrayanes - Asistente Telegram.json` | Flujo principal: FAQ por reglas, clasificación con IA, cotización, pre-reserva, aprobación del dueño con botones, seña con comprobante y derivación a una persona con resumen. Registra cada respuesta en la hoja Log para medir los indicadores. | Mensajes y clics en Telegram |
| `Arrayanes - Liberar vencidas.json` | Recuerda al dueño las pre-reservas pendientes a las 4 h y libera las fechas de las que vencieron, avisando al huésped y al dueño. | Cada hora |
| `Arrayanes - Resumen diario.json` | Envía al dueño el resumen del día: consultas, pre-reservas, señas por cobrar, derivaciones y los indicadores del día (hoja Log). | Todos los días a las 20:00 |
| `Arrayanes - Avisar errores.json` | Error Workflow: si falla cualquiera de los anteriores, avisa al dueño con el workflow, el nodo, el error y un consejo. | Error en otro workflow |

## Diagrama del flujo principal

Violeta: IA. Amarillo: reglas. Verde: intervención humana.

![Diagrama del flujo principal](diagrama-flujo-principal.png)

## Cómo se ven los flujos en n8n

GitHub muestra los `.json` como texto. Estas capturas muestran los nodos tal como están en n8n.

### Asistente Telegram (77 nodos)
![Arrayanes - Asistente Telegram](flujo-asistente-telegram.png)

### Liberar vencidas (12 nodos)
![Arrayanes - Liberar vencidas](flujo-liberar-vencidas.png)

### Resumen diario (7 nodos)
![Arrayanes - Resumen diario](flujo-resumen-diario.png)

### Avisar errores (3 nodos)
![Arrayanes - Avisar errores](flujo-avisar-errores.png)

## Arquitectura

```
Huésped (Telegram)
      │
      ▼
Asistente Telegram ──► Google Sheets (Cabanas, Calendario, Tarifario, Politicas,
      │                               PreReservas, Conversaciones, Log)
      ├─► Claude: clasificar el pedido, redactar la respuesta y resumir para el dueño
      └─► Dueño (Telegram): Aprobar / Rechazar, Seña recibida / No corresponde

Liberar vencidas (cada hora) ─┐
Resumen diario (20:00) ───────┼──► leen y actualizan la misma planilla
                              │
Avisar errores ◄── cualquier falla de los tres workflows
```

## Manejo de fallas

- **Retry On Fail** (3 intentos, 5 s) en todos los nodos que llaman a servicios externos (Telegram, Google Sheets y Claude).
- **Sin reintento a propósito** en los dos nodos que agregan filas (`Guardar pre-reserva` y `Bloquear calendario`): si Google ya escribió la fila y la respuesta se corta, un reintento la duplicaría. Esas fallas las cubre el Error Workflow.
- **Registro de indicadores** (`Armar fila de log` y `Registrar en Log`): una fila por cada respuesta al huésped, con el tipo de respuesta, si se resolvió sin IA, si la cotización salió completa, si se derivó, los segundos de respuesta y el costo medido. Tampoco reintenta, y si falla no corta el flujo: el huésped ya tiene su respuesta.
- **Error Workflow** asignado a los tres workflows.
- **Recordatorio a las 4 h y liberación a las 24 h**, para que ninguna fecha quede bloqueada si el dueño no responde.

## Cómo importarlos

1. En n8n: **Workflows → Import from File**, uno por cada JSON.
2. Crear y asignar las credenciales: **Telegram** (token del bot), **Google Sheets OAuth2** y **Anthropic**. Los JSON no incluyen claves.
3. En los nodos de Google Sheets, elegir una planilla propia con las mismas hojas y columnas (en los JSON figura como `ID_DE_TU_PLANILLA`). Crear además la hoja **Log** con los encabezados de `Hoja Log - encabezados.csv`.
4. Reemplazar `TU_CHAT_ID` por el chat ID del dueño en los nodos que le escriben (nodos de Telegram y constantes `CHAT_DUENO` / `DUENO` de los nodos de código).
5. En **Settings** de cada workflow, asignar `Arrayanes - Avisar errores` como Error Workflow.
6. Publicar los cuatro. Con el Asistente publicado, las pruebas se hacen escribiéndole al bot (no con *Execute*, porque Telegram admite un solo webhook por bot).
