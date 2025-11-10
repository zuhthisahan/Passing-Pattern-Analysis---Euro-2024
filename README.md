# ⚽ Passing Pattern Analysis - UEFA EURO 2024

This project analyzes **passing behaviors** from the UEFA EURO 2024 tournament using **StatsBomb event data**.  
The goal is to move beyond surface-level stats (like pass completion) and **objectively quantify and profile player passing styles**.

Using **Python**, I engineered new KPIs (Progressive Index, Creative Index), applied **machine learning** (K-Means clustering, UMAP) to group players into distinct typologies, and visualized the findings in an **interactive Power BI dashboard**.

---

## 📊 Interactive Dashboard Showcase

The final output is an **interactive Power BI dashboard** designed to explore team tactics, player profiles, and the results of the clustering model.

### 1. Tournament Overview
The main overview dashboard highlights **team-level performance**.  
A key scatter plot compares all 24 teams by their **Creative Index** and **Final Third %**.  
This visual quickly identifies tactical outliers — for example, **England’s position in the bottom half for creativity** despite their run to the final.

### 2. Player Passing Profiles (The 6 Clusters)
This is the core of the machine learning analysis.  
A **UMAP scatter plot** visualizes all 440 players, color-coded by the **6 distinct passing profiles (clusters)** identified by the K-Means model.  
A **radar chart** defines the average style for each cluster, such as *High-Volume Controllers* or *Creative Attackers*.

### 3. Team & Positional Analysis (England Case Study)
This dashboard provides a deep dive into a single team’s tactical DNA.  
For **England**, a scatter plot of *Passes p90* vs. *Creative Index* segments the squad into clear on-pitch roles:

- **Controllers (Top-Right):** Rice, Stones, Guéhi  
- **Specialists (Bottom-Left):** Kane, Toney, Bowen  
- **Dual-Threats (Middle):** Saka, Palmer  

### 4. Player "Passing Fingerprint" (Bukayo Saka Spotlight)
The dashboard also allows a deep dive into individual player “passing fingerprints.”  
For example, **Bukayo Saka’s** radar chart highlights his strong *progressive* and *creative* passing scores, confirming his classification as a **Creative Attacker (Cluster 2)** — alongside players like **Bernardo Silva** and **Arda Güler**.

---

## ⚙️ Methodology

### 🧩 Data Source
- **StatsBomb** open event data for all 51 matches of **UEFA EURO 2024**

### 🧮 Data Preprocessing (`Draft.ipynb`)
- Loaded and parsed JSON event data  
- Engineered new features: *Progressive Passing Index*, *Creative Index*, and *Composite Score*  
- Filtered and aggregated data to the **player level**

### 🤖 Machine Learning (`Draft.ipynb`)
- Normalized features using **StandardScaler**  
- Applied **UMAP** for dimensionality reduction and visualization  
- Implemented **K-Means clustering** to identify 6 player typologies

### 📊 Data Visualization (Power BI)
- Exported final CSV containing player stats and cluster labels  
- Imported data into **Power BI** to build the interactive dashboard  
- Used **DAX** and custom visuals (Radar charts, Synoptic Panel) for the pitch map

---

## 🛠️ Technology Stack

| Category | Tools / Libraries |
|-----------|------------------|
| **Data Analysis** | Python (Pandas, NumPy) |
| **Machine Learning** | Scikit-learn (K-Means, StandardScaler), UMAP |
| **Visualization** | Power BI, Matplotlib, Seaborn |
| **Environment** | Jupyter Notebook |

---

## 📁 Repository Contents

| File / Folder | Description |
|----------------|-------------|
| `Draft.ipynb` | Main Python notebook for data processing, feature engineering, and clustering experiments |
| `Pitch.pdf` | Original project pitch and proposal |
| `POWER_BI_DASHBOARD_GUIDE.md` | Technical setup guide for the Power BI dashboard (data model, DAX measures, visuals) |
| `/outputs/` | Final dashboard screenshots and visual assets used in this README |

---

## ⚠️ Limitations

This analysis is based only on data from **UEFA EURO 2024** (51 matches).  
A player’s behaviour and passing profile here might differ significantly from their **club-level performance**, due to different tactical systems and roles.  
Therefore, this model captures **tournament-specific performance**, not a player’s complete long-term profile.

---
## 📊 Dashboard Overview

Here’s a preview of the Power BI dashboard:
Overall Overview
![Cluster Overview](https://github.com/zuhthisahan/Passing-Pattern-Analysis---Euro-2024/blob/main/Outputs/Overview.PNG)
Cluster Overview
![Cluster Overview](https://github.com/zuhthisahan/Passing-Pattern-Analysis---Euro-2024/blob/main/Outputs/Cluster%20overview.PNG)
Player Performance Metric
![Cluster Overview](https://github.com/zuhthisahan/Passing-Pattern-Analysis---Euro-2024/blob/main/Outputs/Player%20perfromance%20overview.PNG)
Team and Positional Analysis
![Cluster Overview](https://github.com/zuhthisahan/Passing-Pattern-Analysis---Euro-2024/blob/main/Outputs/Team%20and%20Positional%20Analysis.PNG)


## 🔗 Project Workspace

Have a look at the project repository here:  
👉 [Passing Pattern Analysis - UEFA EURO 2024](https://github.com/zuhthisahan/Passing-Pattern-Analysis---Euro-2024)
