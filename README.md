# Salud-Abierta
# [Salud Abierta] · [La gran idea en una frase]
 
**Rol:** Data Analyst Junior en [empresa]. Le reporto a [quién decide].
**Datos:** sintéticos, creados para un caso de estudio.
 
## 1. El problema
- **Situación:** SaludAbierta cuenta con una red de 12 clínicas y registra información sobre citas, pacientes, profesionales, horarios y atenciones.

- **Complicación:** Es necesario identificar oportunidades para reducir el ausentismo, mejorar la utilización de la capacidad disponible y disminuir los tiempos de espera, sin afectar la calidad del servicio ni aumentar innecesariamente los costos.

- **Pregunta:** ¿Cómo puede SaludAbierta optimizar su capacidad operativa, reducir el ausentismo y mejorar los tiempos de espera?
 
## 2. Hipótesis
| # | Hipótesis | Consulta que la prueba |
|---|---|---|
| H1 | Las inasistencias representan una proporción relevante de las citas en las que se esperaba la asistencia del paciente. | sql/01_tamano.sql |

| H2 | Las inasistencias se concentran en determinadas franjas horarias y especialidades, lo que permite identificar dónde priorizar acciones operativas. | sql/02_donde.sql |


| H3 | Las inasistencias pueden representar un valor económico potencial para SaludAbierta, cuya magnitud se puede estimar a partir de los datos disponibles. | sql/03_cuanto_vale.sql |
 
## 3. Los datos
| # | Tabla | Columnas | Descripcion | 
|---|---|---|---|
| 1 |appointments.csv| appointment_id| Identifica cada cita y permite validar que los cruces no la dupliquen.| 
| 2 |appointments.csv| status| citas atendidas y las inasistencias |
| 3 |appointments.csv| specialty_id| permite relacionar cada cita con su especialidad.|
| 4 |appointments.csv| scheduled_start| agrupar las citas por día de la semana y franja horaria.|
| 4 |specialties.csv| specialty_id| información de la especialidad con las citas.|
| 5 |specialties.csv| specialty_name| comparar las inasistencias por especialidad.|
| 6 |specialties.csv| avg_reimbursement_usd| estimar el valor económico potencial asociado a las inasistencias.|
|appointments.csv| 

## 4. Hallazgos
### [Título-conclusión del resultado 1]
### [Título-conclusión del resultado 2]
### [Título-conclusión del resultado 3]
 
## 5. Recomendación
Recomiendo ___ porque ___, y lo mediría con ___.
 
## 6. Límites
Qué dato falta y qué no puedo afirmar con estos datos.
