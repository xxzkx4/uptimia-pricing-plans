# Uptimia precios: ¿cuánto cuestan Básico, Profesional y Empresa, qué entra en cada plan y cuándo conviene pagar al año? (tabla completa y el paso que deja las alertas en silencio)

La página de precios de Uptimia en español muestra tres planes de pago con el cobro anual marcado por defecto: **Básico 9 $/mes, Profesional 39 $/mes y Empresa 199 $/mes**. La prueba dura 30 días, no pide tarjeta y, si no la conviertes, la cuenta pasa sola al plan gratuito, que vigila un sitio web y una API cada 5 minutos.

Al pagar se decide algo más que eso. Al año son 108, 468 y 2.388 dólares frente a 120, 540 y 2.748 si eliges mes a mes. También importa cuántos monitores caben de verdad en cada escalón y una verificación de correo que, si se salta, deja la cuenta registrando caídas sin enviar un solo aviso. Eso último está documentado en una prueba independiente y es lo primero que deberías configurar.

## Qué plan encaja con cada caso

> - **Equipo pequeño, agencia o producto con decenas de endpoints:** Profesional, 39 $/mes con pago anual. Cien comprobaciones, intervalo de 30 segundos, 10 páginas de estado y 10 usuarios.
> - **Uno o dos sitios propios:** Básico, 9 $/mes anuales. Diez comprobaciones, una página de estado y un único usuario, así que no sirve para compartir la cuenta con nadie.
> - **Más de 100 comprobaciones:** pide precio de Empresa antes de decidir. El salto de 39 a 199 $/mes es el que descuadra presupuestos a mitad de ejercicio.
>
> 👉 [Ver los tres planes y alternar entre pago anual y mensual](https://uptimia.com/es/precios?via=li-dcdd2a)

## Los tres planes y el plan gratuito, en una tabla

Los nombres que usa la web en español son Básico, Profesional y Empresa. Los importes de abajo son los de esa página, que muestra el símbolo $. La versión italiana de la misma página muestra euros, así que no conviene dar por hecho una tarifa única global ni convertirla a mano.

| Plan | Comprobaciones e intervalo | Usuarios / páginas de estado | Precio (anual / mensual) | Contratar |
| --- | --- | --- | --- | --- |
| **Básico** | 10 comprobaciones · 1 min | 1 usuario · 1 página | 9 $/mes (108 $/año) · 10 $/mes | [ Empezar con Básico](https://uptimia.com/es/precios?via=li-dcdd2a) |
| **Profesional** | 100 comprobaciones · 30 s | 10 usuarios · 10 páginas | 39 $/mes (468 $/año) · 45 $/mes | [ Empezar con Profesional](https://uptimia.com/es/precios?via=li-dcdd2a) |
| **Empresa** | 1.000 comprobaciones · 30 s | 100 usuarios · 999 páginas | 199 $/mes (2.388 $/año) · 229 $/mes | [ Pedir información de Empresa](https://uptimia.com/es/precios?via=li-dcdd2a) |
| **Gratuito** | 1 sitio + 1 API · cada 5 min | 1 usuario | 0 $, tras la prueba | [ Abrir la prueba de 30 días](https://uptimia.com/es/precios?via=li-dcdd2a) |

El plan gratuito no incluye monitoreo de transacciones, monitoreo de velocidad ni Real User Monitoring, según el propio FAQ. Es una cuota pensada para un proyecto personal, no para un cliente.

El resto de las cuotas cambia bastante entre escalones y conviene mirarlo antes de elegir por el número de comprobaciones:

| Concepto | Básico | Profesional | Empresa |
| --- | --- | --- | --- |
| SSL / dominios | 1 / 10 | 10 / 100 | 100 / 1.000 |
| Zonas DNS / listas negras | 1 / 1 | 10 / 10 | 100 / 100 |
| Heartbeat / API / servidores | 10 / 1 / 1 | 100 / 10 / 10 | 1.000 / 100 / 100 |
| RUM (páginas vistas) | 1 sitio · 150.000 | 5 sitios · 750.000 | 100 sitios · 7.500.000 |
| Comprobaciones avanzadas | 1 | 10 | 100 |
| Intervalo de velocidad | 5 min | 1 min | 1 min |
| Historial de datos | 90 días | 12 meses | 24 meses |
| SMS gratis al mes | 50 | 150 | 500 |
| Políticas de escalado | — | Sí | Sí |
| Informes / alertas personalizadas | — | Personalización | Personalización |

En todos los planes de pago entran el monitoreo de transacciones (login, registro, checkout) cada 10 minutos, los informes diarios, semanales, mensuales y anuales, y comprobaciones desde más de 171 ubicaciones.

## Pago anual o mensual: la diferencia exacta

El pago anual cuesta 9, 39 y 199 $/mes; el mensual, 10, 45 y 229 $. Llevado a doce meses, la diferencia es de 12, 72 y 360 dólares al año. La propia página lo resume como un descuento de **hasta el 13 %** y "más de un mes y medio de servicio gratis".

Ese porcentaje se nota más en Profesional y Empresa (un 13,3 % y un 13,1 % respectivamente) que en Básico, donde ronda el 10 %. Si tu duda es solo de precio, el anual gana en los tres casos.

Hay dos situaciones en las que el mensual tiene sentido. La primera es un proyecto con fecha de fin: una migración, una campaña o un cliente que contrata tres meses. La segunda es que estés evaluando la herramienta con la prueba y no sepas todavía cuántos endpoints vas a meter; pagar el año completo antes de saberlo te ata a un escalón que quizá no era el tuyo. En ambos casos, la diferencia mensual se paga sola con tal de no comprometer doce meses.

La prueba de 30 días no pide tarjeta, así que puedes medir el consumo real antes de la primera factura. 👉 [Comparar el pago anual y el mensual en la página de precios](https://uptimia.com/es/precios?via=li-dcdd2a)

## Cuántos monitores caben de verdad en cada plan

Diez comprobaciones en Básico parecen muchas hasta que las repartes. Un sitio, su API y un entorno de staging son tres; quedan siete para el resto de endpoints. Un equipo con doce servicios no entra: la comprobación número once ya te lleva a Profesional, a 39 $/mes anuales.

Ahí aparece el cálculo que casi nadie hace antes de pagar. Doce endpoints en Profesional significan 39 $/mes para alojar doce comprobaciones, es decir, **30 dólares más al mes que Básico por dos comprobaciones extra**. El coste por comprobación se mueve entre 0,90 $ en Básico, 0,39 $ en Profesional y 0,20 $ en Empresa, siempre con pago anual. Cuanto más arriba, mejor precio unitario y peor ajuste si te pasas por poco.

Dos reglas prácticas salen de ahí. Si estás entre 10 y 15 comprobaciones, conviene consolidar monitores (agrupar rutas en una sola comprobación de API, por ejemplo) antes que subir de plan. Si esperas superar las 100 en el año, pide precio de Empresa por escrito al principio: pasar de 39 a 199 a mitad de año es la sorpresa presupuestaria más común en esta escala.

## El paso que hay que hacer antes de pagar: confirmar el correo

Un análisis de precios publicado en diciembre de 2026 probó la cuenta durante la prueba gratuita y registró tres caídas de cinco minutos cada una, quince minutos de indisponibilidad y una disponibilidad del 96,79 %. Recibió **cero correos de alerta**.

La causa no era el plan. En la página del monitor aparecía un aviso que indicaba que las notificaciones quedaban en pausa hasta confirmar la dirección de correo, y esa confirmación nunca se completó. El producto detectaba y registraba; el aviso nunca salió.

La decisión de diseño se defiende sola: nadie quiere que una herramienta mande correos a direcciones sin verificar. El problema es que la prueba no lo pone en primer plano, y un comprador que solo mira el panel puede concluir que el producto "no avisa" cuando en realidad nunca terminó de activarse la ruta de alerta.

Antes de pagar el primer mes, haz esto:

1. Confirma el correo desde el enlace que llega al registrarte.
2. Crea un monitor de prueba apuntando a una URL que devuelva error (por ejemplo, una ruta que responda 500).
3. Espera la primera comprobación fallida y verifica que el aviso llega al canal que vas a usar de verdad.
4. Repite con un segundo canal si vas a depender de Slack, Teams o WhatsApp, que son los que se rompen sin hacer ruido.

En la misma prueba, la página del monitor marcaba 96,79 % de disponibilidad y la lista de incidentes 95,91 % para los mismos tres eventos. Es una diferencia pequeña y no cambia la decisión de compra, pero conviene saber que las dos pantallas no siempre coinciden cuando compares cifras con un cliente.

## Lo que la tabla no dice

**Las páginas de estado van incluidas y no se venden por separado.** Básico trae una, Profesional diez y Empresa 999. Las diez de Profesional encajan con sus diez usuarios, así que una agencia puede dar una página por cliente y un login por gestor de cuentas. La página de precios no aclara si el dominio propio, el logo y la lista de suscriptores están incluidos en todos los escalones; si la página de estado va a ser de cara al cliente, pregunta antes de contratar.

**Las políticas de escalado y las alertas personalizadas empiezan en Profesional.** En Básico ambas filas aparecen con un guion. Si necesitas que un aviso escale a una segunda persona cuando nadie responde, el plan de 9 $ no lo cubre, por muy pequeño que sea tu proyecto.

**El historial define qué puedes investigar después.** 90 días en Básico, 12 meses en Profesional y 24 en Empresa. Un repaso trimestral de incidentes cabe en Básico; comparar la estabilidad de este noviembre con la del año pasado, no.

**Los SMS se recargan el día 1 de cada mes y no se acumulan.** La documentación de ayuda de la propia marca lo indica: el saldo se sobrescribe al inicio del ciclo natural, no del ciclo de facturación. Cuando queda un 20 % o menos, envían un aviso por correo. Si tu equipo depende del SMS como canal principal, cuenta las 50, 150 o 500 unidades con esa regla.

**Los canales de alerta son amplios:** correo, SMS, Slack, Teams, Discord, Telegram, PagerDuty, Statuspage, Mattermost, Twilio, WhatsApp y webhooks. Para un equipo pequeño que ya vive en varias herramientas, esa lista evita tener que cambiar de flujo de trabajo.

**La cancelación no genera reembolso automático.** Al cancelar, el acceso se mantiene hasta el final del periodo ya pagado y después la cuenta pasa al plan gratuito; la página de precios no publica una política de devolución, solo explica cómo subir o bajar de plan desde el panel. Si necesitas una condición de reembolso por escrito, pídela antes de pagar.

## Dónde queda Uptimia frente a otras herramientas de monitoreo

Su punto débil más claro es el plan gratuito. HetrixTools permite 15 monitores sin pagar, Hyperping 20 con página de estado incluida y Better Stack 10; Uptimia se queda en un sitio más una API. Con diez endpoints, esas tres alternativas no te cobran nada y Uptimia sí.

A partir de cien endpoints la comparación cambia. Hyperping Pro se anuncia a 89 USD/mes en pago mensual, y Better Stack necesita dos bloques de 50 monitores a 25 USD cada uno, unos 50 USD/mes antes de contar asientos de respuesta, según los precios públicos consultados en diciembre de 2026. Profesional, con 39 $/mes anuales, incluye 100 comprobaciones, 10 páginas de estado y 10 usuarios en una sola cuota.

Cuándo no elegir Uptimia: si tu necesidad real es trazabilidad de aplicación, búsqueda de logs o métricas de infraestructura, esto es monitoreo de disponibilidad y no observabilidad completa. Y si solo tienes una web personal, el plan gratuito de otra herramienta te cubre sin pagar.

## Preguntas frecuentes sobre los precios de Uptimia

### ¿Hay plan gratuito?

Sí. Tras la prueba de 30 días, si no actualizas, la cuenta pasa automáticamente al plan "Gratuito": un sitio web y una API, comprobados cada 5 minutos, sin monitoreo de transacciones, velocidad ni RUM.

### ¿Qué pasa cuando termina la prueba?

Uptimia avisa por correo unos días antes. Si no haces nada, la cuenta baja al plan gratuito y no se cobra nada, porque la prueba no pide tarjeta.

### ¿Puedo cambiar de plan o bajar de categoría?

Sí, desde el panel de control y en cualquier momento. Un cambio a la baja se aplica en la fecha de renovación, no de inmediato.

### ¿Qué métodos de pago aceptan?

Tarjeta de crédito Visa, Mastercard y American Express, además de PayPal.

### ¿Desde qué plan hay comprobaciones cada 30 segundos?

Desde Profesional. Básico comprueba cada minuto y su monitoreo de velocidad va cada 5 minutos.

### ¿Cuántos SMS entran en cada plan?

50 al mes en Básico, 150 en Profesional y 500 en Empresa. Se reinician el día 1 de cada mes y no se acumulan de un mes a otro.

## Cómo decidir en dos minutos

Si vigilas entre 1 y 10 endpoints y el presupuesto es cero, empieza por una alternativa con plan gratuito más amplio; Uptimia te va a cobrar 9 $ por algo que otras dan gratis.

Si tienes entre 10 y 100 endpoints, necesitas páginas de estado para clientes y quieres alertas que escalen, **Profesional con pago anual a 39 $/mes** es el escalón correcto: cien comprobaciones, intervalo de 30 segundos, diez páginas y diez usuarios.

Si te acercas a las mil comprobaciones o vas a pasar de cien durante el año, pide una cotización de Empresa antes de contratar Profesional. La diferencia entre 39 y 199 $/mes se lleva mal a mitad de ejercicio.

Dos comprobaciones antes de introducir la tarjeta: que la dirección de correo esté confirmada y que hayas visto llegar un aviso real de prueba, y que la página de estado cubra lo que necesitas en dominio propio y marca. Lo primero depende de ti; lo segundo, de una pregunta al soporte.

👉 [Empezar la prueba de 30 días sin tarjeta y ver los planes al detalle](https://uptimia.com/es/precios?via=li-dcdd2a)
