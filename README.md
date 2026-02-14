# 🧬 GenoMamba
**Hybrid AI Architecture for Genomic Variant Analysis**

> 🚀 **Note:** This project is currently under active development for the **Turkcell Technology Leaders Competition 2026**.

## 📌 Overview
GenoMamba is a state-of-the-art hybrid Artificial Intelligence model designed to classify genetic variants (Pathogenic vs. Benign). By leveraging the linear-time sequence modeling of **State Space Models (Mamba)** combined with **1D-CNNs**, it overcomes the quadratic memory bottleneck of traditional Transformer-based bioinformatics models. 

It is built to run efficiently on consumer-grade hardware (e.g., RTX 5060 Ti 16GB VRAM) while delivering enterprise-level, high-accuracy clinical decision support for Genetic Diagnosis Centers.

## ✨ Key Features
* **Mamba Architecture:** $O(N)$ linear complexity for processing long DNA sequences efficiently.
* **Multi-Modal Fusion:** Combines raw DNA sequence "grammar" with evolutionary conservation data (dbNSFP) and clinical features.
* **Data Privacy (On-Premise):** Designed to run entirely locally on hospital servers, ensuring 100% KVKK and GDPR compliance. No patient DNA leaves the room.
* **Rapid Inference:** Processes clinical VCF files in seconds via a user-friendly Gradio interface.

## 📊 Current Status (TRL-4)
* **Dataset:** Trained on 3.5 Million real clinical variants from the ClinVar database.
* **Baseline Performance:** Achieved 0.85 AUC and 80.4% F1-Score on unseen test splits.
* **Optimization:** Fully optimized for 16GB VRAM using Mixed Precision (AMP) and Gradient Accumulation techniques.

## 🚀 Roadmap
- [x] Proof of Concept (PoC) and Baseline Model Training
- [x] Local Web UI (Gradio) Implementation
- [ ] Integration of dbNSFP evolutionary scores (Targeting 93%+ AUC)
- [ ] Hospital Pilot Studies & Retrospective Validation
- [ ] CE-IVD Certification Pipeline

---
*The complete PyTorch codebase, training scripts, model weights, and architectural documentation will be published in this repository following the conclusion of the initial competition evaluation phases.*
