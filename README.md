<div align="center">
  <img src="assets/logo.svg" alt="Regenerative Crop Rotation Recommender Logo" width="96" height="96" />

  <h1>Regenerative Crop Rotation Recommender</h1>

  <p>
    <strong>AI-powered crop selection, 4-season regenerative rotation planning, explainable feature insights, and biofertilizer guidance — built with Random Forest &amp; Streamlit.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
    <img src="https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
    <img src="https://img.shields.io/badge/Test%20Accuracy-99.55%25-10B981?style=for-the-badge" alt="Accuracy 99.55%" />
    <img src="https://img.shields.io/badge/Crops-22%20Classes-0D9488?style=for-the-badge" alt="22 Crops" />
  </p>

  <p>
    <a href="#-overview">Overview</a> •
    <a href="#-key-features">Features</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-model--explainability">Model &amp; Explainability</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-project-structure">Project Structure</a>
  </p>

  <br />

  <img src="assets/hero_preview.png" alt="Regenerative Crop Rotation Recommender Dashboard Preview" width="100%" />
</div>

---

## 🌱 Overview

**Regenerative Crop Rotation Recommender** transforms raw soil nutrient readings (`N`, `P`, `K`, `pH`) and local climate conditions (`temperature`, `humidity`, `rainfall`) into an actionable, multi-season farming plan.

Instead of stopping at a single-crop prediction, the application pairs a **99.55% accurate Random Forest classifier** with domain-informed **4-season crop rotation rules**, **per-prediction feature contribution charts**, and **targeted biofertilizer recommendations** to support long-term soil fertility and sustainable yields.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🧪 **Interactive Soil & Climate Controls** | Adjust 7 real-time Streamlit sliders for Nitrogen, Phosphorus, Potassium, Temperature, Humidity, Soil pH, and Rainfall. |
| 🎯 **Confidence & Top-3 Crop Ranking** | Displays the primary recommended crop, exact model confidence percentage, and probability bars for the top 3 candidate crops. |
| 🔄 **4-Season Rotation Planner** | Generates a color-coded 4-season crop sequence (`Season 1` through `Season 4`) across 24 mapped crop rotation rules. |
| 📊 **Explainable AI Breakdown** | Plots a horizontal bar chart showing which soil and climate factors drove the recommendation relative to the median contribution score. |
| 🌿 **Biofertilizer Guidance** | Provides crop-specific biological soil-health tips (e.g., *Azolla*, *Mycorrhizal fungi*, *Rhizobium*, *Trichoderma*). |

---

## 🏗 Architecture

```mermaid
flowchart LR
    A["Regenerative_Crop_Rotation_Recommender.csv<br/>(2,200 samples · 22 crops)"] --> B["crop_rotation_recommender.ipynb<br/>(80/20 Stratified Split + LabelEncoder)"]
    B --> C["RandomForestClassifier<br/>(n_estimators=100 · 99.55% Acc)"]
    C --> D["Serialized Artifacts<br/>crop_model.pkl & label_encoder.pkl"]
    D --> E["app.py (Streamlit UI)<br/>7 Soil & Climate Sliders"]
    E --> F["Top-3 Probabilities &<br/>Feature Contribution Plot"]
    E --> G["4-Season Rotation Plan<br/>(24 Crop Rules)"]
    E --> H["Biofertilizer<br/>Recommendation"]
```

---

## 📈 Model & Explainability

The predictive engine is trained in [`crop_rotation_recommender.ipynb`](crop_rotation_recommender.ipynb) on [`Regenerative_Crop_Rotation_Recommender.csv`](Regenerative_Crop_Rotation_Recommender.csv):

- **Dataset:** `2,200` rows × `8` columns (`N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall`, `label`) — perfectly balanced with `100` samples for each of the `22` crops.
- **Train / Test Split:** `80%` training (`1,760` samples) / `20%` testing (`440` samples) using `stratify=y_encoded` and `random_state=42`.
- **Classifier:** `RandomForestClassifier(n_estimators=100, random_state=42, n_jobs=-1)` paired with `LabelEncoder`.
- **Evaluation:** Achieves **`99.55%` accuracy** on the held-out test set, alongside confusion matrix analysis, global feature importance, and `shap.TreeExplainer` interpretability.
- **Live App Explanation:** In [`app.py`](app.py), each prediction computes `model.feature_importances_ * normalized_input` and highlights features above and below the median contribution threshold.

<div align="center">
  <img src="assets/ai_explanation.png" alt="Sample Feature Contribution Score and Global Random Forest Feature Importance" width="100%" />
</div>

---

## 🎛 Input Parameters & Supported Crops

### Soil & Climate Input Ranges (`app.py`)

| Feature | Unit | Slider Range | Default Value |
| :--- | :--- | :---: | :---: |
| **Nitrogen (`N`)** | ratio | `0 – 140` | `50` |
| **Phosphorus (`P`)** | ratio | `0 – 145` | `50` |
| **Potassium (`K`)** | ratio | `0 – 205` | `50` |
| **Temperature** | °C | `0.0 – 50.0` | `25.0` |
| **Humidity** | % | `0.0 – 100.0` | `60.0` |
| **Soil pH** | pH | `0.0 – 14.0` | `6.5` |
| **Rainfall** | mm | `0.0 – 300.0` | `100.0` |

<details>
<summary><strong>🌾 View all 22 trained crops &amp; 24 rotation-rule mappings</strong></summary>

<br />

- **22 Dataset Crops (`Regenerative_Crop_Rotation_Recommender.csv`):**
  `apple`, `banana`, `blackgram`, `chickpea`, `coconut`, `coffee`, `cotton`, `grapes`, `jute`, `kidneybeans`, `lentil`, `maize`, `mango`, `mothbeans`, `mungbean`, `muskmelon`, `orange`, `papaya`, `pigeonpeas`, `pomegranate`, `rice`, `watermelon`

- **24 Rotation Rule Keys (`app.py`):**
  Includes all 22 dataset crops plus `wheat` and `sugarcane`, with a default fallback sequence of `['wheat', 'maize', 'chickpea']`.

</details>

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/yashmogal2611/Regenerative-Crop-Rotation-Recommender.git
cd Regenerative-Crop-Rotation-Recommender
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch the Streamlit app

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (typically `http://localhost:8501`) in your browser, adjust the soil and climate sliders, and click **Get My Crop Rotation Plan**.

---

## 📁 Project Structure

```text
Regenerative-Crop-Rotation-Recommender/
├── assets/
│   ├── logo.svg                        # Project vector logo
│   ├── hero_preview.png                # Dashboard preview image
│   └── ai_explanation.png              # Feature contribution & importance visual
├── app.py                              # Streamlit web application
├── crop_rotation_recommender.ipynb     # EDA, Random Forest training & SHAP notebook
├── Regenerative_Crop_Rotation_Recommender.csv  # 2,200-sample balanced agricultural dataset
├── crop_model.pkl                      # Serialized RandomForestClassifier model
├── label_encoder.pkl                   # Serialized scikit-learn LabelEncoder
├── requirements.txt                    # Python runtime dependencies
└── README.md                           # Project documentation
```

---

## 📓 Training & Notebook Workflow

If you want to retrain or explore the data pipeline in [`crop_rotation_recommender.ipynb`](crop_rotation_recommender.ipynb):

1. **Exploratory Data Analysis** — Inspects dataset shape (`2200 × 8`), class balance, feature histograms, and Pearson correlation heatmap.
2. **Model Training & Validation** — Trains the 100-tree Random Forest classifier and outputs the classification report and confusion matrix.
3. **Explainability & Export** — Evaluates `shap.TreeExplainer` values and exports `crop_model.pkl` and `label_encoder.pkl`.

---

<div align="center">
  <p>Built for data-driven, regenerative agriculture 🌾</p>
  <a href="#top">⬆️ Back to Top</a>
</div>
