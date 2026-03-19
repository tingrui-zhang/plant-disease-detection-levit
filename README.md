# Plant Disease Detection Using Dual-Stream LeViT

This repository presents a portfolio-oriented version of an academic group project on plant disease detection using lightweight vision transformers (LeViT). The project focuses on tomato leaf disease classification using a dual-stream architecture that combines color-based augmentation and structure-aware preprocessing for robust and efficient image classification.

## Overview

Plant disease detection is an important computer vision task in smart agriculture. In this project, we study automated multi-class classification of tomato leaf diseases using the PlantVillage dataset and a dual-stream LeViT-192 architecture.

The proposed model uses two complementary image representations:

- **Color-jittered images** to improve robustness to illumination, brightness, contrast, and saturation changes
- **K-means segmented images** to emphasize structural and disease-relevant regions of the leaf

Features extracted from the two streams are fused through an MLP classifier to improve classification accuracy while maintaining efficient inference.

## Key Features

- Dual-stream LeViT-192 architecture
- Color jittering for appearance robustness
- K-means clustering for structural emphasis
- Late fusion of complementary feature representations
- Comparative evaluation against multiple CNN baselines
- Ablation studies on both input streams and LeViT components

## Dataset

This project uses the **PlantVillage tomato leaf subset**, which contains **18,160 images** across **10 classes**:

- Bacterial spot
- Early blight
- Healthy
- Late blight
- Leaf mold
- Septoria leaf spot
- Spider mites
- Target spot
- Mosaic virus
- Yellow leaf curl virus

## Methodology

### 1. Dual Input Streams
Two synchronized views are generated for each input image:

- A **color-jittered RGB image**
- A **K-means clustered / segmented image**

### 2. Feature Extraction
Each stream is processed by a separate **LeViT-192** backbone used as a feature extractor.

### 3. Late Fusion
The extracted embeddings from both streams are concatenated and passed to an **MLP fusion head** for final classification.

## Results

The reported performance of the proposed dual-stream LeViT model includes:

- **Test accuracy:** 98.6%
- **Precision:** 98.5%
- **Recall:** 98.5%
- **F1-score:** 98.6%
- **Throughput:** 159.45 images/sec

The model achieves strong classification performance while maintaining high throughput, making it suitable for real-time agricultural applications.

## Repository Structure

This repository is based on the original project notebooks, including:

- `Model.ipynb` — main dual-stream LeViT training and evaluation pipeline
- `K_mean_Preprocessing.ipynb` — K-means preprocessing for segmented leaf images
- `Tesing_alternatives.ipynb` — comparison with alternative baseline models
- `Ablation_LeViT192_Components.ipynb` — ablation on LeViT internal components
- `Ablation_DualStream_maskingColor_keepK.ipynb` — ablation with the color stream masked
- `Ablation_DualStream_maskingK_keepColor.ipynb` — ablation with the K-means stream masked

## Tech Stack

- Python
- PyTorch
- timm
- NumPy
- Jupyter Notebook / Google Colab
- Matplotlib
- tqdm

## How to Run

1. Clone the repository
2. Install the required dependencies
3. Prepare the PlantVillage tomato leaf dataset
4. Open the notebooks in Jupyter Notebook or Google Colab
5. Run preprocessing, training, evaluation, or ablation notebooks as needed

## Project Context

This repository is a cleaned and portfolio-oriented version of a group academic project originally developed for **ECSE552**. It is maintained here to present the technical workflow, model design, and experimental structure in a more concise and accessible format.

## Contributors

This project was originally completed as a group academic project.

Portfolio version maintained by:
- **Tingrui Zhang**

Original group contributors:
- Tingrui Zhang
- Yushu Zhao
- Jianbin Cheng

## Contact

For academic or professional inquiries, feel free to connect with me via LinkedIn or ORCID.
