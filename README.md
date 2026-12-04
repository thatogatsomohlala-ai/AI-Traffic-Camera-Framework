# AI-Powered Traffic Camera Framework for Intelligent Urban Management

## Project Overview

This project presents an AI-powered traffic camera framework designed to support intelligent urban traffic management using existing traffic camera infrastructure.

The experimental implementation uses the YOLOv8 object detection model to identify and count vehicles from traffic-camera footage. The detected vehicle counts are used to estimate traffic density and identify potential traffic anomalies through statistical analysis.

## Experimental Implementation

The laboratory experiment includes:

- Traffic-video dataset preparation.
- Vehicle detection using YOLOv8.
- Vehicle counting and traffic-density estimation.
- Rolling statistical calculations.
- Anomaly detection using a three-standard-deviation threshold.
- Visualisation and export of experimental results.

## Dataset

The experiment uses traffic-camera footage from the UA-DETRAC dataset, including the MVI_20061 video sequence.

## Technologies Used

- Python
- Google Colab
- YOLOv8 (Ultralytics)
- OpenCV
- NumPy
- Pandas
- Matplotlib

## Project Files

- `Untitled0.ipynb` – Original Google Colab experimental notebook.

Additional experimental evidence, source code and results will be organised in this repository.

## Research Project

This repository supports the research project titled:

**AI-Powered Traffic Camera Framework for Intelligent Urban Management**

The implementation is an offline proof-of-concept experiment and does not represent a live municipal traffic-management deployment.
