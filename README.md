# Disability Classification Model – BioBERT Fine-Tuned (Graduation Project)

This repository contains the full training code and documentation for a **BioBERT-based text classification model** developed as part of the *Special Needs Knowledge Sharing Platform* graduation project.

The model is designed to classify user-generated posts into **20+ disability-related subcategories**, supporting the platform in detecting user needs, routing content, and generating personalized assistance.

---

## 🧠 Project Overview

Users on the platform can share posts describing challenges, symptoms, or experiences related to various disabilities.  
The goal of this model is to automatically classify these posts into precise subcategories such as:

- ADHD  
- Autism Spectrum Disorder  
- Dyslexia / Learning Disabilities  
- Visual Impairment  
- Hearing Impairment  
- Speech & Language Disorders  
- Physical Disabilities  
- Mental Health Conditions  
- Developmental & Cognitive Disorders  
… and more.

The classifier enables:
- Better content organization  
- Tailored recommendations  
- Improved doctor review workflow  
- Enhanced accessibility features

---

## 📈 Model Performance

The model achieved:

- **Accuracy:** 99%  
- **F1-Score:** Very high across all classes  
- Balanced predictions across all subcategories  
- Minimal confusion between similar disabilities

The model was evaluated using a stratified test set after fine-tuning.

---

## 🧪 Training Pipeline

The full training process is included inside the notebook (`model_training.ipynb`) and contains:

1. Importing and preparing the dataset  
2. Cleaning & preprocessing text  
3. Mapping subcategories to numerical labels (`label2id.json` / `id2label.json`)  
4. Tokenizing using the BioBERT tokenizer  
5. Fine-tuning using HuggingFace Trainer  
6. Validation, metrics, and error analysis  
7. Exporting the trained model to HuggingFace  

---

## 🚀 HuggingFace Model

The trained model is hosted on HuggingFace for easy API usage by backend & frontend teams.

👉 **HuggingFace Model:**  
*https://huggingface.co/yazied49/disabilityy_model_final/tree/main*

