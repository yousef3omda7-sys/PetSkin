# PetSkin

PetSkin is a research prototype for classifying pet skin images. The training notebook combines a convolutional neural network (CNN), EfficientNetB0, and a Vision Transformer (ViT). It is not a veterinary diagnostic tool.

## Training notebook

1. Open [`updated (1).ipynb`](New%20folder/updated%20%281%29.ipynb) in Jupyter with a Python environment that includes TensorFlow, TensorFlow Hub, and Pillow. The notebook was saved with Python 3.10; the exact package versions were not recorded.
2. From the notebook's working directory, put your labeled images in `data/train/<class>/`, `data/valid/<class>/`, and `data/test/<class>/`. Use the same class folder names in each split. To use a different dataset location, set `PETSKIN_DATA_DIR` before starting Jupyter.
3. Run the notebook to train the model and evaluate it on the test split. The first run needs internet access to download pretrained model components. The dataset and trained models are not included in this repository.

## Web interface

[`index (1).html`](New%20folder/index%20%281%29.html) is an interface prototype, not a standalone app. Its Analyze button sends the selected image to an external Hugging Face Space. This repository does not include a working inference server, and predictions depend on that service being online. Do not submit private images.
