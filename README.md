# Hospital Operations, Revenue & Clinical Insights Dashboard (Power BI)

Interactive Power BI dashboard analyzing hospital patient demographics, department performance, revenue, and clinical insights. An end-to-end Business Intelligence project analyzing patient demographics, admission trends, departmental workload, treatment revenue, and clinical performance across 50 patients, 7 departments, 165 recorded monthly visits, and 1.27M in total billing (built on a sample healthcare dataset) using **Microsoft Power BI**.

==========================================================================================================

# Dashboard Previews:

### 1. Hospital Overview (Patient Profile & Admission Trends)
![Hospital Overview](Hospital_Overview.jpg)

### 2. Department Performance Analysis
![Department Performance Analysis](Department_Performance_Analysis.jpg)

### 3. Revenue and Treatment Analysis
![Revenue and Treatment Analysis](Revenue-Treatment_Analysis.jpg)

### 4. Doctor Performance and Clinical Insights
![Doctor Performance Clinical Insights](Doctor_Performance_Clinical_Insights.jpg)

===========================================================================================================

# Business & Analytical Questions Answered (Page-by-Page)

## Page 1: Hospital Overview (Patient Profile & Admission Trends)
1. **Overall Scale & Gender Split:**
   - What is the total patient volume (**50**)?
   - How is it split between **Female (30)** and **Male (20)** patients, and are there any upcoming   scheduled visits (**0**)?
     
2. **Age Demographics:**
   - Which age group accounts for the highest share of hospital admissions (**65+** leads, followed by `0-17`, `18-45`, and `46-65`)?
     
3. **Peak Admission Days:**
   - Which day of the week experiences the highest inpatient intake (**Monday** leads with **11 admissions**, followed by Friday and Thursday)?
     
4. **Seasonality & Monthly Volume:**
   - How do patient admissions fluctuate month-over-month from **Aug 2024 to Jul 2025** (peaking in **Jan 2025 with 7 admissions** and **Aug 2024 with 6**)?
     
5. **Hospital Discharge Status:**
   - What proportion of patients are currently **Discharged (24)** versus **Under Observation (18)** or **Admitted (8)**?
--------------------------------------------------------------------------------------------------------
## Page 2: Department Performance Analysis
1. **Departmental Footprint & Stay Metrics:**
   - How many active departments operate (**7**)?
   - What is the hospital-wide average length of stay (**16.88 days**)?
   - What is total monthly visit volume (**165 visits**)?
     
2. **Monthly Visit Share:**
   - Which departments handle the largest share of monthly visits (**Oncology: 32 visits / 19.39%**, **Orthopedics: 27 visits / 16.36%**)?
     
3. **Status Breakdown by Unit:**
   - How do Admitted, Discharged, and Under Observation patient ratios vary across each individual department?
     
4. **Length of Stay Bottlenecks:**
   - Which departments require the longest inpatient recovery times (**Cardiology: 22.75 days**, **Neurology: 21.50 days**) versus the shortest (**Psychiatry: 12.00 days**)?
     
5. **Unique Patient Volume per Unit:**
   - How many unique patients does each department serve (**Psychiatry** leads with **10 patients**)?
---------------------------------------------------------------------------------------------------
## Page 3: Revenue and Treatment Analysis

1. **Doctor Revenue Contribution:**
   - How does each doctor contribute cumulatively toward the **1.27M** total hospital billing (led by **Peter Peterson: 0.19M**, **Sean Lawson: 0.15M**, and **Fernando Henderson: 0.15M**)?
2. **Most Frequent Treatments:**
   - Which medical interventions are administered most often (**Medication: 11**, **Chemotherapy: 9**, **Therapy:      9**, **Radiation: 8**, **Surgery: 7**, **Observation: 6**)?
3. **Revenue Share by Department:**
   - Which departments generate the highest total billing (**Psychiatry: 249.95K**, **Orthopedics: 209.78K**, **Pediatrics: 191.17K**) compared to lower-billing units (**Oncology: 70.65K**)?
------------------------------------------------------------------------------------------------------
##  Page 4: Doctor Performance and Clinical Insights

1. **Doctor Workload vs. Stay Duration:**
   - How does each doctor's patient volume compare against their patients' average admission duration (**Peter Peterson** handles the highest workload at **10 patients**, while **Sherri Potts** averages the longest stay at **21.25 days**)?
2. **Top Clinical Diagnoses:**
   - Which medical conditions drive the most hospital visits (**Depression: 10**, **Cancer: 10**, and **Asthma:  10** tie at the top, followed by **Fracture: 7**, **Hypertension: 6**, **Diabetes: 5**, and **Skin Allergy: 2**)?
3. **Doctor Efficiency Quadrant:**
   - How do individual doctors cluster when comparing total patient volume against average length of stay?
--------------------------------------------------------------------------------------------------------
## Pages 5 & 6: Advanced Distribution & Trend Views *(Included in PDF & `.pbix`)*

1. **Treatment Volume Funnel:** How does patient volume step down across treatment stages from **Medication (11)** down to **Observation (6)**?
2. **Departmental Share Shifts Over Time:** Which departments gain or lose patient share month-over-month between **Aug 2024 and Jul 2025**?
   
============================================================================================================

#  Visuals & Charts Used:
* **Page 1 — Hospital Overview:** KPI Cards, Clustered Column Chart, Clustered Bar Chart, Smooth Line Chart, and Donut Charts.
* **Page 2 — Department Performance:** KPI Cards, Pie Chart, 100% Stacked Bar Chart, Clustered Column Chart, and Summary Table.
* **Page 3 — Revenue & Treatment Analysis:** Waterfall Chart, KPI Card, Clustered Bar Chart, and Treemap.
* **Page 4 — Doctor Performance & Clinical Insights:** Line & Clustered Column Combo Chart, Clustered Bar Chart, and Scatter Plot.
* **Pages 5 & 6 — Advanced Views:** Funnel Chart and Ribbon Chart.

==============================================================================================================

# Actionable Business Recommendations:
* **Bed & Extended-Care Planning:** Allocate dedicated long-stay bed capacity in **Cardiology (22.75 days)** and **Neurology (21.50 days)** to prevent inpatient bottlenecks.
* **Monday Intake Staffing:** Increase front-desk and nursing shift coverage on **Mondays**, which consistently experience the highest weekly admission volume (**11 admissions**).
* **Targeted Clinical & Pharmacy Support:** Prioritize specialist availability and medication/chemotherapy inventory for high-incidence conditions (**Depression, Cancer, and Asthma**).

==============================================================================================================

# 🛠️ Technical Skills & Features Implemented:
* **Power Query (ETL):** Cleaned hospital records, standardized admission/discharge dates, and structured categorical age, status, and department fields.
* **Data Modeling:** Built relational connections across patient, admission, department, treatment, doctor, and billing tables.
* **DAX (Data Analysis Expressions):** Created custom KPI measures for patient counts, gender splits, average admission duration (`16.88`), monthly visit totals (`165`), and cumulative billing (`1.27M`).
* **Interactive UX & Slicers:** Implemented cross-filtering and multi-attribute slicers (**Gender, Admission Date/Month, Status, Department, Treatment, and Doctor**) for dynamic exploration.

==============================================================================================================

#  Repository Files
* `Hospital Dataset Analysis_PowerBI.pbix` — Complete 6-page interactive Power BI Desktop file (download to test slicers, inspect data models, and view DAX formulas).
* `Hospital Dashboard_PowerBI.pdf` — Complete 6-page PDF report export for quick offline or mobile viewing.
