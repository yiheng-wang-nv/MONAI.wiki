## Solutions of other github projects

### [ONNX](https://github.com/onnx/models)

The Open Neural Network Exchange (ONNX) Model Zoo contains a collection of pre-trained models contributed by community member. It uses Git LFS to store model files.

The model zoo contains multiple text and vision tasks, and for each task, each model has its own subfolder which contains model weights, readme and some other necessary files.

For example, the following link is the place to store the `yolov4` model which is used in object detection and segmentation:

https://github.com/onnx/models/tree/main/vision/object_detection_segmentation/yolov4

It collects various interesting models (paper), and encourage people to contribute the model (by submit a PR) according to the [contribution guide](https://github.com/onnx/models/blob/main/contribute.md).

### [timm](https://github.com/rwightman/pytorch-image-models)

The Pytorch Image Models (timm) is a repository that contains the implementations of popular models, as well as the train/validation scripts to reproduce the performance. Different from ONNX, timm saves the implementations into the repository, and put weights into Github releases.

### [Cadene](https://github.com/Cadene/pretrained-models.pytorch)

It is a library that contains popular 2d computer vision models. Similar as timm, it includes the implementations of models in the repository. The different place is that all weights are saved outside of Github.

## MONAI Model Zoo Proposal

### Github Page

As for MONAI Bundle based model zoo, I think we can create a new repository under `Project-MONAI`. The directory of the model zoo is like:

![image](https://user-images.githubusercontent.com/68361391/167088671-3786eb9e-eb1c-4a09-babc-ac1de876cd9d.png)

### PR Requirements (Draft)

* Bundle format, it should meet the requirements of [MONAI Bundle Specification](https://docs.monai.io/en/latest/mb_specification.html).
* Reproducibility, a clear description about how to reproduce the performance (accuracy and/or speed) should be included, and reviewers are able to achieve the same train/val/inference results.
* Other necessary information (in a unified format), such as the version number with the change logs. It will be helpful to automatically collect the updates.

### Large Files

A bundle may include large files such as model weights, we may also need to discuss about when and how to handle them. The following are two of the possible ways.

#### 1. Provide Download Links of Large Files

Users can submit a PR that includes a bundle except all large files (a file larger that 100MB is considered as [large file](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)). For all large files, a `yml/json` file which contains a mapping between the download link and the destination (local path) should be provided. If the PR is passed the review and merged, an automatic script will be used to grab the large files into the bundle path, then compress the bundle into the stored place (ngc/Github release).

![Screen Shot 2022-05-06 at 4 00 00 PM](https://user-images.githubusercontent.com/68361391/167091603-f1c36495-535f-49d9-9e0e-332ea2d2f9f1.png)

#### 2. Include Large Files via Using Git LFS

In this way, user can use the command like `git lfs pull --include="[path to bundle weights].pt" --exclude=""` to grab their expected large files.

### Next Step

Automatic CI/CD to check the format of bundles.