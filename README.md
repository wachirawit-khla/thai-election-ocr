# Thai Election OCR and Image Processing

A Google Colab notebook for preparing Thai election document images for OCR and extracting election table data.

## Workflow

1. Connect Google Drive and locate the source image folder.
2. Detect images containing large table grids using OpenCV morphology and contour detection; copy matching images to a separate folder.
3. Detect and remove long scan-line artifacts with OpenCV inpainting.
4. Load a submission template, identify frequently occurring party names, and normalize Thai vote numerals for downstream extraction.

The notebook is named `600805_Thai_Election_OCR_Kaggle_Competition.ipynb`. It is designed for a Colab environment and uses Google Drive paths.

## Requirements

The first notebook cells install system and Python dependencies. The workflow uses:

- Poppler utilities
- `azure-ai-formrecognizer`
- `thefuzz`
- `opencv-python` / OpenCV
- `numpy`, `pandas`, `tqdm`, and `beautifulsoup4`
- Google Colab and Google Drive

Some dependencies are imported in later cells even if they are not installed explicitly in the notebook's setup cells; install any missing packages in the Colab runtime before continuing.

## Input files and paths

The notebook expects election images in `/content/drive/MyDrive/images` and writes table-containing images to `/content/drive/MyDrive/images_with_tables`. Later cells also refer to `/content/submission_template.csv` and a `/content/cleaned_images` output folder. Update these paths to match your Drive and competition files.

## Run

Upload or open the notebook in Google Colab, review the input paths and credentials/configuration for any OCR services, then run the cells in order. The image filtering and cleaning steps use local OpenCV processing; OCR and submission construction may require additional configuration and data files.

## Data and privacy

Competition images, templates, credentials, and generated outputs are not included in this repository. Do not commit private data or service credentials.
