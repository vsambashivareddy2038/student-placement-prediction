# 🎓 Student Placement Prediction using Machine Learning

A Machine Learning-based web application that predicts whether a student is likely to get placed based on academic performance, technical skills, internships, certifications, and extracurricular activities.

## 🚀 Live Demo

**[Click here to use the Student Placement Prediction App](https://student-placement-predictionn.streamlit.app/)**

## 📌 Problem Statement

The objective of this project is to predict whether a student will get placed based on various academic and skill-related factors.

This application analyzes student profiles and uses a trained Machine Learning model to predict placement outcomes.

## 🖥️ Application Preview

![Application UI](screenshots/app_ui.png)

## 📂 Project Structure

![Project Structure](screenshots/project_structure.png)

## 📊 Dataset Preview

![Dataset Preview](screenshots/dataset_preview.png)

## 📋 Dataset Features

### Input Features

- branch
- college_tier
- cgpa
- backlogs
- coding_skills
- dsa_score
- aptitude_score
- communication_skills
- ml_knowledge
- system_design
- internships
- projects_count
- certifications
- hackathons
- open_source_contributions
- extracurriculars

### Target Variable
- `placement_status`

### Removed Column
- `salary_package_lpa`

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Jupyter Notebook

## ⚙️ Machine Learning Workflow

1. Dataset Collection
2. Data Cleaning and Preprocessing
3. Train-Test Split
4. Feature Scaling using StandardScaler
5. Categorical Feature Encoding:
   - OneHotEncoder – Branch
   - OrdinalEncoder – College Tier
6. Model Training using Logistic Regression
7. Model Evaluation
8. Model Serialization using Pickle
9. Web Application Development using Streamlit
10. Cloud Deployment using Streamlit Community Cloud

## 🤖 Model Used

**Logistic Regression**

Logistic Regression is used as the classification algorithm to predict whether a student is likely to get placed based on the provided input features.

## 📈 Model Performance

**Accuracy Achieved: 69.96%**

![Model Accuracy](screenshots/model_accuracy.png)

## 🔍 Prediction Example

The application accepts student academic and skill-related information and generates a placement prediction.

![Prediction Result](screenshots/prediction_result.png)

## 📁 Project Folder Structure

```text
student-placement-prediction/
│
├── data/
├── notebook/
├── screenshots/
│   ├── project_structure.png
│   ├── dataset_preview.png
│   ├── model_accuracy.png
│   ├── app_ui.png
│   └── prediction_result.png
│
├── .gitignore
├── app.py
├── model.pkl
├── requirements.txt
└── README.md
```

## 💻 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/vsambashivareddy2038/student-placement-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd student-placement-prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser at the local Streamlit URL.

## 🔮 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Experiment with Random Forest and other classification algorithms
- Feature engineering
- Improve model performance
- Add salary package prediction
- Implement user authentication
- Develop an interactive placement analytics dashboard

## 🌐 Deployment

The application is deployed using **Streamlit Community Cloud**.

**Live Application:** https://student-placement-predictionn.streamlit.app/

## 👨‍💻 Author

**V. Samba Shiva Reddy**

B.Tech – Computer Science and Engineering (AI & ML)

**GitHub:** [@vsambashivareddy2038](https://github.com/vsambashivareddy2038)

---

⭐ If you find this project useful, consider giving the repository a star!
