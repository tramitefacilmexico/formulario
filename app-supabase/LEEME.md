# Prototipo de la app propia (etapa 0)

CRM y cotizador con **datos ficticios**, solo en esta computadora. Plan completo en `..\propuesta-app.md`.

## Abrirlo
**En línea (29-nov-2026):** https://tramitefacilmexico.github.io/app/ — repositorio PÚBLICO `tramitefacilmexico/app` (GitHub Pages). Para actualizarlo, desde la carpeta TFM: `bash app-tfm/herramientas/publicar-pagina.sh <carpeta-temporal-nueva> "mensaje"` (solo copia los archivos de la página; nunca el servidor ni lo interno). Cambiar `VERSION` en `sw.js` cuando cambien archivos.

**En esta computadora:**
En Claude Code: preview «prototipo-app-tfm» (`.claude\launch.json`). A mano, desde la carpeta `TFM`:

```powershell
python -m http.server 8765 --bind 127.0.0.1 --directory app-tfm
```

y abrir http://localhost:8765. En Chrome/Edge/Brave se puede instalar (icono de instalar en la barra de direcciones).

## Qué hay
Diseño con los colores del sitio (marino, azul y verde), menú lateral (barra inferior en celular), modo oscuro automático y buscador rápido con **Ctrl K** o **/** (prospectos, cotizaciones y acciones).

- **Inicio:** seguimientos de hoy o atrasados (con botón «Mañana» para posponer), embudo, actividad reciente, cotizaciones por vencer, totales.
- **Prospectos:** vista de lista o de **tablero** (arrastrar una tarjeta cambia el estado), buscar, filtrar por estado, ficha con etapas clicables, línea de actividad (notas y cotizaciones) y siguiente seguimiento; avisa si el WhatsApp o correo ya existe.
- **Cotizaciones:** folio automático, buscador de trámites, resumen fijo a la derecha, varios trámites y personas, extras, descuento, pagos oficiales aparte por moneda, vista previa del mensaje de WhatsApp (copiar o abrir con el texto, nunca se envía solo), PDF con formato de documento. Estados Borrador → Enviada → Aceptada → Pagada; Vencida se calcula por la vigencia y se puede renovar. Guarda el precio del día; al enviar/aceptar mueve al prospecto a Cotizado/Ganado.
- **Precios:** catálogo con los precios públicos del sitio al 29-nov-2026; cada cambio guarda el precio anterior.
- **Ajustes:** probar como Dueña, Administrador o Equipo (Equipo no cambia precios ni descuentos), vigencia, respaldo JSON, volver a los datos ficticios, historial.

## Archivos
`datos.js` es la única capa de datos (hoy `localStorage`); en la etapa 1 se cambia por la hoja nueva vía Apps Script sin tocar las pantallas (`app.js`). `semilla.js` tiene el catálogo y los datos ficticios.

No capturar clientes reales aquí: los datos viven sin respaldo en el navegador.

## Etapa 1: datos en Google
La app tiene dos modos (Ajustes → Conexión): **Local** (lo de arriba) y **Google**, que guarda en una hoja nueva con cuentas, permisos y respaldo diario.

- **Etapa A (29-nov): el servidor de la app vive DENTRO del proyecto de Operación** (`formulario-tramites/App.gs`) y sus datos en la hoja de Operación, en pestañas «App · Personas», «App · Usuarios», etc. Se sube con clasp junto con Operación (ver `memoria/clasp-push-flujo.md`); la app usa la misma URL /exec de Operación (`config.js`). La primera petición copia sola los datos de la hoja vieja «App TFM · datos» (`1fYjcdsF…`, queda intacta) y deja constancia en la propiedad `APP_MIGRADA` y en el historial. Mudanza hecha y verificada el 29-nov (versión @144 de Operación). El proyecto aparte (script `1I4Y-1KRF…`, implementación `…ROba1A`) queda retirado y su código (`servidor/`) se quitó de aquí (está en el historial de git); si un navegador tiene guardada su URL, la app la ignora (`urlVieja`).
- **Publicar (lo hace Iván):** en el editor del script, Implementar → Nueva implementación → Aplicación web; Ejecutar como «Yo», Acceso «Cualquier usuario». Autorizar y copiar la URL (termina en `/exec`).
- **Primera vez:** en la app, Ajustes → Conexión → Google → pegar la URL → «Probar y usar». Sale «Primera instalación»: la primera cuenta debe usar el correo dueño del proyecto y queda como Administrador. Se cargan solos los precios del catálogo y se programa el respaldo diario (3 a. m., carpeta «Respaldos · App TFM», 30 días).
- **Cuentas:** Ajustes → Cuentas del equipo → Agregar cuenta (Dueña, Administrador o Equipo). Sale un código de un solo uso (7 días) con un mensaje para copiar; la persona entra con «Tengo un código» y pone su contraseña. El mismo botón «Código» sirve para recuperar una contraseña olvidada.
- **Seguridad:** contraseñas con sal y hash (nunca en claro), sesiones de 14 días, bloqueo 15 min tras 5 intentos fallidos, permisos revisados en el servidor (Equipo no cambia precios, honorarios ni descuentos, ni borra, ni ve cuentas), aviso si dos personas editan lo mismo a la vez, historial de todo.
- **Probar sin Google:** `node app-tfm/herramientas/simulador.js` corre `formulario-tramites/App.gs` con hojas imitadas en memoria (http://127.0.0.1:8766/exec); la hoja simulada es la de Operación.

- **Recuperar un respaldo** (en el editor de Apps Script, menú de funciones):
  - `verificarRespaldoMasReciente`: no cambia nada; compara cuántas filas tiene cada pestaña en la hoja y en el último respaldo (ver «Registro de ejecución»).
  - `restaurarRespaldoMasReciente`: primero respalda lo actual, luego copia los datos del último respaldo a la hoja y cierra todas las sesiones. Como lo actual queda como respaldo más reciente, volver a ejecutarla deshace la recuperación.
  - Para recuperar uno más viejo: en la carpeta de respaldos, manda a la papelera los más nuevos y ejecuta `restaurarRespaldoMasReciente`.

## Etapa 2: casos
- **Cómo nace un caso:** al registrar el pago de una cotización se crea un caso por persona y por trámite (una visa de EE. UU. para 2 personas = 2 casos). No se crean a mano ni se duplican.
- **Pasos por trámite** (Casos → Pasos por trámite): copiados de los tableros de Operación (`Tableros.gs`); EE. UU. es el flujo PR-01 de Roxana, con sus 19 pasos y mensajes. La Dueña y el Administrador pueden cambiar responsable, qué hacer, plazo y mensaje, agregar, quitar u ordenar pasos y apagar un trámite («Crea casos al pagarse»). Los casos que ya existen conservan sus pasos.
- **Reglas de avance iguales a Operación:** si «¿Documentos completos?» es No, EE. UU. pasa a redactar, enviar y esperar faltantes, y vuelve a revisión (en los demás, regresa al formulario); DHL solo si lo contrata; la preparación de la entrevista solo en primera vez; el seguimiento sigue diario hasta Aprobada o Negada. No deja avanzar sin el dato que pide el paso (resaltado).
- **Plazos** con la misma notación y horario que Operación (lunes a viernes, 9 a 18 h, corte 15 h): horas hábiles, horas corridas, días hábiles, el mismo día, revisión diaria y días antes de la cita.
- **Pantallas:** lista con filtros (Míos, Atrasados, Esperan al cliente, Abiertos, Terminados), el caso con su paso actual, mensaje de WhatsApp ya llenado, datos, lista de pasos y bitácora; Inicio muestra los casos que te tocan o van atrasados y el menú marca los atrasados.
- En modo local los pasos de EE. UU. van sin los mensajes internos (esos solo viven en el servidor).

## Etapa 3: formularios y documentos (conectados a los actuales)
Decisión de Iván (29-nov): no se rehacen los formularios; la app se conecta a los que ya usan los clientes.
- Cada caso tiene **Link del formulario del cliente** y **Carpeta de Drive**. El link se sigue creando en Operación («Crear link») y los archivos caen en Drive como hoy; pegado en el caso, sale en los mensajes donde va `{link}`. Solo acepta enlaces que empiecen con `https://`.
- **Documentos:** cada caso muestra los que pide el formulario de su trámite (Falta · Recibido · No aplica), con «Opcional» y «Según sus respuestas» cuando aplica. En el paso «Revisar» avisa cuántos obligatorios faltan (no bloquea; manda «¿Documentos completos?»).
- La lista sale de `formulario-tramites/Campos.gs` con `node app-tfm/herramientas/generar-documentos.js` (genera `documentos.js`; volver a correrlo si cambian los documentos de un formulario).
- No cambió el servidor: no hace falta publicar otra versión.

**Antes de datos reales (reglas de la propuesta):** probar recuperar un respaldo, actualizar el aviso de privacidad y decidir dónde se publica la página para el equipo (hoy solo corre en esta computadora).

## Velocidad (29-nov)
El servidor lee cada pestaña una sola vez por petición y, al cargar, todas juntas en una sola llamada (servicio avanzado de Sheets, en `appsscript.json`). Si ese servicio fallara, sigue funcionando con lecturas separadas. Medir: `node herramientas/simulador.js` cuenta las llamadas a la hoja (`llamadas`); `SIN_SHEETS=1` imita no tener el servicio.

**Velocidad 2 (29-nov, tfm-app-17/18):** cada llamada a Google cuesta 1-3 s aunque esté vacía, así que la app casi no espera llamadas:
- `datos.js`: «todo» y las lecturas de Operación se guardan en el aparato (`localStorage` `tfm-copia-todo` / `tfm-copia-op`, ligadas a la sesión; se borran al salir o si vence). Se pinta con lo guardado y se pide lo nuevo detrás (`leerOp` en `operacion.js`; el evento `tfm-datos` repinta Inicio/Prospectos/Cotizaciones/Casos/Precios). Nunca se repinta mientras alguien escribe (`cuandoLibre` en `app.js`) ni si ya cambió de pantalla (`vistaN`).
- `Datos.operacion` ya no espera a «todo». Lecturas (`LECTURAS_OP`): se guardan, se reintentan una vez si Google corta y no se piden dos veces a la vez. Cualquier otra op cambia algo: sube `generacionOp` (lo que venía en camino ya no se pinta) y olvida las copias afectadas (`SOLO_CAMBIAN_CON`). opFicha/opPerfil/opArchivos/opHistorial ni se guardan ni borran (`NEUTRAS_OP`).
- Precarga (`precargasOp`): 1,2 s después de abrir, cada 4 min y tras guardar algo, en dos lotes paralelos (acción `lote` de App.gs; sin ella, de 3 en 3).
- `sw.js`: los archivos de la app salen de la copia guardada y se actualizan detrás (con una versión nueva hay que abrir dos veces para verla).
- Servidor (`App.gs`): `lote` (hasta 15 lecturas en una llamada, solo de la lista `LOTE_LECTURAS_`), sesión recordada 5 min en CacheService (`sesionGuardada_`; cualquier cambio de cuentas o sesiones la invalida: `sesionesCambiaron_`), y en lecturas Enlaces se lee una sola vez por petición (`OP_SOLO_LECTURA_` en `opEnlacesDatos_`).
- Simulador: `LATENCIA=1500 LOG=1` imita el costo de Google y anota cada llamada (ya puesto en «simulador-app-tfm-2»).

## Importar de Operación (29-nov)
Ajustes → «Importar de Operación» (Dueña o Administrador). Lee «Tableros - Casos» y «Enlaces» de la hoja de Operación (solo lectura; `OPERACION_ID` en `Codigo.js`). Primero muestra qué haría; al importar hace un respaldo y crea cada caso en su mismo paso, con link del formulario, carpeta y datos, y el prospecto si su WhatsApp no existe. No importa casos «Prueba…», trámites que la app no tiene (ESTA) ni pasos que no existan. Reimportar actualiza los casos que no se hayan cambiado en la app; los cambiados se respetan. El simulador trae una Operación ficticia para probarlo (vista previa «simulador-app-tfm», puerto 8768).

## Operación dentro de la app (fase 1, 29-nov)
- **Roles** iguales a Operación: Rox, Lisette, Amelia, Iván (Rox e Iván pueden todo).
- **Sin puente (etapa A):** la app pide `{ accion: "op", op: "opCrear", args }` a su servidor, que llama la misma función op… con una llave de un solo uso (`llamarOp_`, `appUsuarioOp_` en App.gs). `Puente.gs` se quitó; el archivo de Drive «TFM · secreto del puente app-Operación (no compartir)» y la propiedad `PUENTE_SECRETO` ya no se usan (borrarlos solo con permiso de Iván).
- **Pantallas** (`operacion.js`): Links, Trámites (con «Revisar carpetas», solo Rox e Iván) y Seguimiento (fase 2: Recordatorios = opSeguimiento, Atrasados = opAtrasados, Por revisar = opPorRevisar para todos; Carpetas = opCarpetas… y Ausencias = opAusencias/opCobertura/opCorreoAtrasados solo Rox e Iván) y Administración (fase 3, solo Rox e Iván: opCorte/opCorteCierra, opResumen/opResumenAnio, opTarifas, opActividad, opMensajes/opMensajeGuarda, opPlantillas/opPlantillaGuarda). Una entrada de MENU con cuarto elemento true solo se muestra a Rox e Iván. Fase 4: China integral (las funciones panel… de Panel.gs por opPanel de App.gs, con lista cerrada) y Fichas (opClientes, opFicha, opPerfil, opArchivos, opHistorial), para todos los roles. Tema claro/oscuro: <html data-tema>, botón #cambiar-tema, localStorage «tfm-tema» (sin elegir, sigue al sistema). opAtrasados y opAusencias son nuevas en App.gs (envuelven tbTodos y la cobertura; la lógica de filtrar atrasados, atrasadosDe_, no toca la hoja). En el simulador, Operación es de mentira (`herramientas/operacion-simulada.js`) pero la revisión de la llave es la real de App.gs.

## Operación → app: comparación final (fase 5, 29-nov)
| Operación (`OperacionPagina.html`) | En la app |
|---|---|
| Agregar personas y links | Links → Crear (con formulario) y «Sin formulario» (opAgregar) |
| Links creados (+ exportar) | Links (exportar: Rox e Iván) |
| Trámites (estatus, notas, marcar varias, exportar, borrados) | Trámites (igual; «Revisar carpetas») |
| Fichas de clientes / Ficha 360 | Fichas |
| Por revisar · Seguimiento · Atrasados | Seguimiento (Atrasados usa los casos de la app) |
| Carpetas por vincular · ausencias · correo de atrasados | Seguimiento → Carpetas / Ausencias |
| Corte, Resumen, Tarifas, Actividad, Mensajes, Plantillas | Administración |
| China integral (Panel, `?panel=1`) | China integral |
| Tableros y «Mis tareas» | Casos e Inicio de la app (desde la importación, los casos solo avanzan en la app) |
| Guía | No se pasa: describía la página vieja |

**Apagar la página vieja:** Administración → «Página de Operación» (opPaginaVieja, propiedad `OP_PAGINA_APAGADA`). Apagada, `?op=1` y `?panel=1` muestran «se mudó a la app» con el enlace (`paginaMudada_` en App.gs). Se enciende igual, sin publicar. Formularios de clientes, links y carpetas no cambian. Antes de apagar: cuentas de Roxana, Lisette y Amelia en la app.
**Respaldos del 29-nov:** código en `tramitefacilmexico/respaldo-codigo` (d1d4c6b) y copia de la hoja «RESPALDO 29-nov-2026 antes de apagar Operación · …» en Drive.

## La app manda (30-nov, tfm-app-19)
`formulario-tramites/AppCasos.gs` conecta los casos de la app con el resto de Operación (misma hoja):
- **Formulario recibido** (Code.gs → `appFormularioRecibido_`): mueve el caso a revisión o lo crea. Solo si la app no puede (China, trámite sin pasos o un error) lo atienden los tableros.
- **Avance que ve el cliente** (`appEstatusCliente_`) y **estatus en Trámites** (`appSincroniza_`, al cambiar de paso, estado o resultado): salen del caso de la app.
- **Atrasados del correo diario, Actividad, historial, Fichas y casos en Links/Trámites** incluyen los casos de la app (los de tableros ya importados no se duplican).
- **Reemitir o eliminar un link, cambiar un nombre y borrar una persona** actualizan o borran también sus casos de la app.
- **Casos → «Nuevo caso»** (acción `casoNuevo`) y **«Crear link del formulario»** dentro del caso (acción `casoLink`; usa `tbNuevoLink_`, la misma de los tableros).
- China integral sigue en su pantalla; China estándar se crea con «Nuevo caso».

## Campo por campo (30-nov, tfm-app-21)
- Ficha por nombre `#ficha/n:<nombre>` (desde Trámites, Links, Seguimiento y el caso): edita estatus, ID / correo y notas (`guardaTramite`), WhatsApp de sus casos, links (copiar, grupo, auditoría), carpetas (revisar) y «Ver grupo» (`#tramites/<texto>`).
- `misNombres`/`tocaA` (casos.js): «Míos» de Casos e Inicio incluye a quien se cubre (opLogin → cubre).
- No se pasaron: la Guía, «Revisar la hoja» (opSalud) y la cola de guardado sin conexión.

## Instalar (30-nov, tfm-app-23)
- `manifest.webmanifest` + `sw.js`. `logo.png` e íconos (logo de la empresa sobre blanco) se generan desde `herramientas/logo-original.png` con `python -I app-tfm/herramientas/generar-iconos.py <carpeta temporal>`. `icono.svg` (letras TFM) ya no se usa.

## Importar de Odoo (30-nov, tfm-app-28)
1. Odoo → CRM → vista **Lista**; quitar el filtro «Mi flujo»; en Filtros marcar **Perdido**, **En curso** y **Ganado** (unos 2,449).
2. Marcar la casilla del encabezado → «Seleccionar todo» → engrane → **Exportar**: Oportunidad, Nombre del contacto, Cliente, Teléfono, Correo electrónico, Etapa, Creado el, Activo, Razón de pérdida; formato XLSX.
3. App → Ajustes → **Importar de Odoo** (Rox o Iván): elegir el archivo, revisar la vista previa e importar. El archivo tiene datos de clientes: no va al repositorio y conviene borrarlo después.
- `odoo.js` lee y agrupa (nombre + teléfono o correo; las familias que comparten número quedan separadas). Cliente = algún lead en trámite, pagado o finalizado; Perdido = todos archivados; si no, Nuevo (últimos 3 meses) o Contactado. Acción `importarProspectos` (App.gs): no borra ni pisa; repetir no duplica.
