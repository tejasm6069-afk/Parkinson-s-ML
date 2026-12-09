# NeuroVoice AI — Acoustic Parkinson's Evaluation

An end-to-end clinical screening platform that analyzes acoustic voice biomarkers to support the early detection of Parkinson's disease. Built with a React frontend, a FastAPI machine learning inference server, and Supabase PostgreSQL logging, the application translates predictive analytics into actionable patient care pathways and downloadable medical documentation.

**Inference API:** [parkinson-s-ml.onrender.com](https://parkinson-s-ml.onrender.com)

---

## Key Features

* **Acoustic Biomarker Analysis:** Evaluates uploaded patient voice feature CSVs using a pre-trained Random Forest classifier and `StandardScaler` pipeline.
* **Dynamic Schema Template Generation:** Automatically generates and streams a blank CSV template (`GET /download_template`) synchronized with the exact acoustic features expected by the model.
* **Clinical PDF Report Generation:** Generates formatted, downloadable screening reports client-side via `jsPDF`, complete with diagnostic status, model confidence scores, timestamps, and medical disclaimers.
* **Actionable Care Pathways:**
  * **High-Risk Results (`prediction_code === 1`):** Directs users to integrated telehealth specialist scheduling (via Cal.com) and local movement disorder clinic search.
  * **Healthy Control Results (`prediction_code === 0`):** Provides evidence-based neuro-protective nutrition guidelines (`/diet-plans`) and brain-health lifestyle routines (`/lifestyle`).
* **Automated Diagnostic Logging:** Persists anonymized screening predictions and patient metadata (`id`, `gender`, `ai_prediction`, `status`) to a Supabase PostgreSQL database.
* **Responsive Medical UI:** Custom design system featuring fluid page transitions, staggered card animations (`framer-motion`), and animated SVG confidence rings.

---

## Model Performance & Clinical Metrics

Evaluated on a hold-out test set of **152 samples**, the unified Random Forest model prioritizes high sensitivity (recall) to minimize false negatives in clinical screening scenarios:

| Metric | Healthy Control (Class 0) | Parkinson's Detected (Class 1) | Overall / Weighted |
| :--- | :---: | :---: | :---: |
| **Precision** | 0.84 | 0.86 | 0.85 |
| **Recall (Sensitivity)** | 0.54 | **0.96** | 0.86 |
| **F1-Score** | 0.66 | **0.91** | 0.84 |
| **Support** | 39 | 113 | 152 |
| **Accuracy** | — | — | **85.53%** |

### Confusion Matrix ($N = 152$)
* **True Positives (109):** Parkinson's cases accurately flagged (**96% recall**).
* **True Negatives (21):** Healthy controls accurately cleared.
* **False Positives (18):** Healthy controls flagged for precautionary clinical follow-up.
* **False Negatives (4):** Missed positive cases.

---

## System Architecture

```mermaid
flowchart TD
    UI["React Frontend (Vercel)<br/>Upload CSV • Confidence Ring • jsPDF"] -->|POST /upload_and_predict| API["FastAPI Server (Render)<br/>Schema Validation & In-Memory Parsing"]
    API --> ML["ML Inference Engine<br/>StandardScaler + Random Forest (.joblib)"]
    ML -->|Prediction & Probabilities| API
    API -->|Insert Record| DB[("Supabase PostgreSQL<br/>patient_data table")]
    API -->|JSON Response| UI
```

### Acoustic Feature Pipeline
The model evaluates high-dimensional acoustic representations derived from sustained phonation and speech recordings:
1. **Static MFCCs:** 13-dimensional Mel-Frequency Cepstral Coefficients capturing vocal tract configuration.
2. **Delta & Delta-Delta Coefficients:** First- and second-order temporal derivatives modeling articulatory dynamics, spectral velocity, and acceleration.
3. **Teager-Kaiser Energy Operator (TKEO):** Tracks instantaneous signal energy across adjacent samples to detect vocal-fold micro-tremors and modulation irregularities.

---

## Tech Stack

* **Frontend:** React, React Router, Framer Motion, jsPDF, CSS3
* **Backend:** Python, FastAPI, Uvicorn, Pandas, Scikit-learn, Joblib
* **Database:** Supabase (PostgreSQL)
* **Deployment:** Vercel (Frontend), Render (Backend API)

---

## Local Setup & Installation

### Prerequisites
* Node.js (v18+)
* Python (3.9+)
* A Supabase project (optional; the API runs in graceful degraded mode if credentials are omitted)

### 1. Clone the Repository
```bash
git clone [https://github.com/tejasm6069-afk/parkinson-detect.git](https://github.com/tejasm6069-afk/parkinson-detect.git)
cd parkinson-detect
```

### 2. Backend Setup (FastAPI)
Navigate to your backend directory, install dependencies, and start the Uvicorn server:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install fastapi uvicorn pandas scikit-learn joblib python-multipart supabase python-dotenv
```

Create a `.env` file inside the `backend` folder:
```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_or_anon_key
```

Ensure `unified_parkinsons_model.joblib`, `unified_scaler.joblib`, and `unified_features.joblib` are present in the backend directory, then start the server:
```bash
uvicorn main:app --reload --port 8000
```

### 3. Frontend Setup (React)
Open a new terminal in your frontend directory:
```bash
cd frontend
npm install
npm run dev
```
*(Note: Update `API_BASE` in `src/App.jsx` to `http://localhost:8000` when testing against your local backend server.)*

---

## API Reference

### `POST /upload_and_predict`
Accepts a `multipart/form-data` CSV file containing patient acoustic features, validates column alignment against `unified_features.joblib`, scales the input vector, logs the output to Supabase, and returns diagnostic probabilities.

**Response Example:**
```json
{
  "filename": "patient_01.csv",
  "prediction_code": 1,
  "diagnosis": "Parkinson's Detected",
  "confidence": 89.42,
  "message": "Data analyzed and logged to database."
}
```

### `GET /download_template`
Dynamically streams a blank `blank_patient_template.csv` file containing the required `id`, `gender`, and curated model feature headers.

---

## Medical Disclaimer
*NeuroVoice AI is an AI-assisted screening tool developed for academic and research purposes only. Its outputs do not constitute a formal medical diagnosis and should not replace evaluation by a qualified neurologist or healthcare professional.*
