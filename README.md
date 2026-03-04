# 📖 LSTM Next Word Predictor (Hamlet Dataset)

A deep learning based **Next Word Prediction** system built using **LSTM (Long Short-Term Memory)** networks trained on Shakespeare's *Hamlet* text.
The model predicts the next word in a sequence based on learned language patterns.

---

## 🚀 Project Overview

This project implements a Recurrent Neural Network (RNN) using LSTM layers to perform next-word prediction on literary text.

The model was trained on the **Hamlet dataset** and deployed using **Streamlit** for an interactive user interface.

---

## 🧠 Model Architecture

* Embedding Layer
* LSTM Layer(s)
* Dense Output Layer (Softmax)
* Optimizer: Adam
* Loss Function: Categorical Crossentropy

---

## 📊 Training Details

* Dataset: Hamlet (Shakespeare)
* Epochs: 100
* Final Accuracy: **73.89%**
* Task Type: Multi-class classification
* Text preprocessing: Tokenization + Sequence Padding

---

## 🖥️ Streamlit UI

An interactive web interface allows users to:

* Enter a text sequence
* Predict the next word
* Generate multiple predictions

To run the app:

```bash
streamlit run app.py
```

---

## 📂 Project Structure

```
lstm-next-word-predictor/
│
├── app.py                # Streamlit UI
├── train.py              # Model training script
├── model.h5              # Saved trained model
├── tokenizer.pkl         # Saved tokenizer
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Streamlit
* Scikit-learn

---

## 📈 Sample Prediction

Input:

```
To be or not to
```

Output:

```
be
```

---

## 🎯 Future Improvements

* Use Bidirectional LSTM
* Train on larger Shakespeare corpus
* Deploy on cloud (Render / Streamlit Cloud)
* Add temperature-based text generation

---

## 👨‍💻 Author

Utkarsha Mahendra Etam
Artificial Intelligence & Data Science Graduate
Passionate about NLP and Generative AI

---

## ⭐ If you like this project

Give it a star on GitHub!

```
```
