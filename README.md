# ❤️ Cardiovascular Risk Prediction System

An AI-powered web application that predicts the probability of cardiovascular disease using machine learning and explainable AI techniques.

---

## 📌 Project Overview

This project uses clinical and lifestyle data to estimate cardiovascular disease risk.
The system was trained using a real-world cardiovascular dataset and deployed through a professional Streamlit web interface.

The application also integrates SHAP explainability to provide human-readable insights into prediction results.

---
<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/daa0d2d9-9495-4239-8ffb-453d861b8be9" />
<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/ef710c65-5ad5-418f-8acf-3939d8786f20" />

# 🚀 Features

✅ Cardiovascular disease risk prediction
✅ Interactive Streamlit web application
✅ Explainable AI using SHAP
✅ Probability-based risk assessment
✅ Human-readable risk explanations
✅ Feature engineering (BMI, Pulse Pressure)
✅ Handles imbalanced medical data using SMOTE
✅ Professional dashboard-style UI

---

# 🧠 Machine Learning Pipeline

### Models Used

* LightGBM Classifier

### Techniques Applied

* Feature Engineering
* Data Cleaning
* Standard Scaling
* SMOTE Oversampling
* Probability Prediction
* SHAP Explainability

---

# 📊 Dataset Features

The model uses the following clinical and lifestyle features:

| Feature        | Description                                  |
| -------------- | -------------------------------------------- |
| age            | Patient age                                  |
| gender         | Male/Female                                  |
| height         | Height in cm                                 |
| weight         | Weight in kg                                 |
| ap_hi          | Systolic blood pressure                      |
| ap_lo          | Diastolic blood pressure                     |
| cholesterol    | Cholesterol level                            |
| gluc           | Glucose level                                |
| smoke          | Smoking status                               |
| alco           | Alcohol consumption                          |
| active         | Physical activity                            |
| BMI            | Body Mass Index (engineered feature)         |
| pulse_pressure | Difference between systolic and diastolic BP |

---

# 🖥️ Application Preview

The application allows users to:

* Enter patient information
* Analyze cardiovascular risk
* View probability-based predictions
* Understand prediction reasoning through SHAP explanations

---

# 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* LightGBM
* SHAP
* Streamlit
* Matplotlib
* Imbalanced-learn (SMOTE)

---

# 📂 Project Structure

```bash
SemesterProject/
│
├── app.py
├── train.py
├── predict.py
├── data_preprocessing.py
├── model.pkl
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

---

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Application

## Train the Model

```bash
python train.py
```

---

## Launch Streamlit App

```bash
streamlit run app.py
```

---

# 🌐 Deployment

This project can be deployed easily using:

* Streamlit Cloud
* Render
* Hugging Face Spaces

---

# 🔍 Explainable AI (SHAP)

The system integrates SHAP (SHapley Additive Explanations) to:

* Explain individual predictions
* Highlight risk-driving features
* Improve model transparency

Example insights:

* High blood pressure increasing risk
* Elevated BMI contributing to prediction
* Lifestyle factors lowering risk

---

# ⚠️ Disclaimer

This application is intended for educational and research purposes only.
It should not be used as a substitute for professional medical advice or diagnosis.

---

# 📈 Future Improvements

* Multi-model comparison (XGBoost, CatBoost)
* PDF health reports
* User authentication
* Historical prediction tracking
* Cloud database integration
* Real-time API deployment

---

# 👩‍💻 Author

Developed by Tehmina Khan

---

# ⭐ If You Like This Project

Consider giving the repository a star ⭐ on GitHub.
