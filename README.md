# Interactive Image Segmentation using Vision Transformers

An interactive computer vision project exploring point-guided
object segmentation using MAE-pretrained Vision Transformers.

## Project Overview

The system enables users to select and refine objects through
positive and negative clicks, generating pixel-level segmentation
masks through iterative inference.

## Model Architecture

- Backbone: Vision Transformer (ViT-B/16)
- Pretraining: Masked Autoencoder (MAE)
- Input Resolution: 448 × 448
- Patch Size: 16 × 16
- Transformer Layers: 12
- Attention Heads: 12
- Feature Extraction: SimpleFPN
- Decoder: MLP-based segmentation head

## Planned Improvements

- Adaptive-resolution inference
- Uncertainty-based click recommendations
- Inference latency optimisation
- Interactive web application
- Comparative performance benchmarking

## Technology Stack

Python | PyTorch | OpenCV | NumPy | Vision Transformers

## Acknowledgements

This project builds upon the MIT-licensed SimpleClick
implementation by Liu et al., ICCV 2023.

[Original Repository](https://github.com/uncbiag/SimpleClick)

---

## Original Implementation Documentation
