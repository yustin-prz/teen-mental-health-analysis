# Teen Mental Health & Social Media — Dashboard Analysis

Preparación de datos y dashboard interactivo de 4 páginas sobre salud mental adolescente y uso de redes sociales. El análisis cubre 1,200 registros de adolescentes entre 13 y 19 años, explorando la relación entre el tiempo en redes sociales, la calidad del sueño, el rendimiento académico y los niveles de estrés, ansiedad y adicción.

---

## Problema

¿Cómo afecta el uso de redes sociales a la salud mental de los adolescentes? Este análisis busca identificar patrones entre el tiempo en pantalla, la plataforma usada y los indicadores de bienestar mental, con el objetivo de caracterizar perfiles de riesgo y factores protectores.

---

## Dataset

| Campo | Detalle |
|---|---|
| Población | Adolescentes de 13 a 19 años |
| Registros | 1,200 |
| Variables originales | 13 |
| Variables tras transformación | 20 |
| Valores nulos | 0 |

### Variables originales

| Columna | Descripción | Tipo |
|---|---|---|
| `age` | Edad del adolescente | Numérica |
| `gender` | Género | Categórica |
| `daily_social_media_hours` | Horas diarias en redes sociales | Numérica |
| `platform_usage` | Plataforma principal (Instagram, TikTok, Both) | Categórica |
| `sleep_hours` | Horas de sueño por noche | Numérica |
| `screen_time_before_sleep` | Horas de pantalla antes de dormir | Numérica |
| `academic_performance` | Rendimiento académico (GPA 2.0–4.0) | Numérica |
| `physical_activity` | Horas de actividad física | Numérica |
| `social_interaction_level` | Nivel de interacción social presencial | Categórica |
| `stress_level` | Nivel de estrés (1–10) | Numérica |
| `anxiety_level` | Nivel de ansiedad (1–10) | Numérica |
| `addiction_level` | Nivel de adicción a redes (1–10) | Numérica |
| `depression_label` | Indicador de depresión (0/1) | Binaria |

### Columnas creadas en la preparación

| Columna nueva | Descripción |
|---|---|
| `age_group` | Grupo etario: 13-14, 15-16, 17-19 años |
| `social_media_segment` | Uso de redes: Bajo (1-2h), Moderado (2-5h), Alto (5-8h) |
| `sleep_quality` | Calidad de sueño: Insuficiente, Adecuado, Óptimo |
| `wellbeing_index` | Índice de bienestar compuesto (0–100) |
| `risk_score` | Promedio de estrés + ansiedad + adicción |
| `risk_level` | Segmento de riesgo: Bajo, Moderado, Alto |
| `excessive_screen_before_sleep` | Flag: pantalla ≥2.5h antes de dormir (Sí/No) |

---

## Dashboard en Power BI — 4 páginas

### Página 1 — Resumen general
- 5 tarjetas KPI: total adolescentes, bienestar promedio, estrés, ansiedad y horas en redes
- Distribución por plataforma, género y grupo de edad
- Distribución por nivel de riesgo mental
- Segmentador interactivo por género

### Página 2 — Redes sociales y salud mental
- Scatter plot: horas en redes vs nivel de estrés por segmento de uso
- Estrés y ansiedad promedio comparado por plataforma
- Nivel de adicción promedio por plataforma
- Horas en redes sociales por grupo de edad
- Segmentador interactivo por plataforma

### Página 3 — Sueño y rendimiento académico
- GPA promedio por calidad de sueño
- Horas de sueño promedio por grupo de edad
- Scatter: tiempo de pantalla antes de dormir vs GPA
- GPA promedio por segmento de uso de redes
- KPIs: horas de sueño promedio y pantalla antes de dormir

### Página 4 — Perfil de riesgo
- Índice de bienestar por nivel de riesgo
- Distribución de adolescentes por nivel de riesgo (dona)
- Estrés, ansiedad y adicción comparados por grupo de edad
- Bienestar por segmento de uso de redes
- Tabla de perfil de alto riesgo: estrés 7.80 · ansiedad 7.90 · adicción 7.50 · bienestar 34.90/100

---

## Hallazgos principales

- El **59.5%** de los adolescentes está en riesgo moderado y el **23.7%** en alto riesgo
- Los adolescentes que usan **ambas plataformas (Both)** reportan los niveles más altos de estrés y ansiedad
- El perfil de **alto riesgo** tiene un índice de bienestar de apenas **34.9 sobre 100**, con estrés y ansiedad promedio cercanos a 8/10
- Mayor tiempo de pantalla antes de dormir correlaciona con **menor GPA** — visible en el scatter de la página 3
- Los adolescentes con sueño **óptimo (>8h)** tienen mejor rendimiento académico que los de sueño insuficiente
- El uso **alto de redes (5-8h)** se asocia con mayores niveles de estrés que el uso bajo o moderado

---

## Estructura del repositorio

```
teen-mental-health-analysis/
│
├── data/
│   ├── Teen_Mental_Health_Dataset.csv       # Dataset original
│   └── teen_mental_health_clean.csv         # Dataset preparado (generado por el notebook)
│
├── notebooks/
│   └── 01_preparacion.ipynb                 # Limpieza y feature engineering
│
├── Teen_Mental_Health_Dashboard.pbix        # Dashboard interactivo en Power BI
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Cómo reproducir

```bash
# 1. Clonar el repositorio
git clone https://github.com/yustin-prz/teen-mental-health-analysis.git
cd teen-mental-health-analysis

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Correr el notebook de preparación (genera el CSV limpio)
python -m jupyter notebook notebooks/01_preparacion.ipynb

# 4. Abrir el dashboard en Power BI Desktop
# Archivo → Abrir → Teen_Mental_Health_Dashboard.pbix
```

> **Nota:** Es necesario correr `01_preparacion.ipynb` primero para generar `teen_mental_health_clean.csv` antes de abrir el dashboard en Power BI.

---

## Herramientas

![Python](https://img.shields.io/badge/Python-3.14-blue?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-2.2-blue?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square)
![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow?style=flat-square)

---

## Autor

**Yustin Eduardo Pérez Castro**  
[LinkedIn](https://www.linkedin.com/in/yustin-prz/) · [GitHub](https://github.com/yustin-prz)
