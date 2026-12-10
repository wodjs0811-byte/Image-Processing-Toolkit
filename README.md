# Image Processing Toolkit

## 1. Project Overview

Image Processing Toolkit is a simple image processing application developed using Python, OpenCV, and Streamlit.

Users can upload images and apply various image processing techniques through an easy-to-use web interface.

## 2. Main Features

- **Image Upload:** Upload JPG, JPEG, and PNG images.
- **Grayscale Conversion:** Convert color images into grayscale images.
- **Gaussian Blur:** Apply a blur effect to images.
- **Edge Detection:** Detect image edges using the Canny algorithm.
- **Image Resizing:** Adjust image dimensions while maintaining its aspect ratio.
- **Brightness Adjustment:** Control image brightness.
- **Contrast Adjustment:** Adjust image contrast.
- **Image Rotation:** Rotate images by 90, 180, or 270 degrees.
- **Image Download:** Download processed images in PNG format.

## 3. Technologies Used

- Python
- OpenCV
- NumPy
- Streamlit

## 4. Project Structure

```text
Image-Processing-Toolkit/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── examples/
    ├── original.jpg
    ├── result.png
    ├── sample2.jpg
    └── sample3.jpg
```

## 5. Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move to the project directory:

```bash
cd Image-Processing-Toolkit
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## 6. How to Run

Run the following command in the terminal:

```bash
streamlit run main.py
```

The application will open in your web browser.

1. Upload an image.
2. Select an image processing method from the sidebar.
3. View the original and processed images.
4. Download the processed image.

## 7. Example

The `examples` folder contains sample images used to demonstrate the image processing features.

- Original Image: `examples/original.jpg`
- Processed Image: `examples/result.png`

## 8. References

- OpenCV Documentation: https://docs.opencv.org/
- Streamlit Documentation: https://docs.streamlit.io/
- NumPy Documentation: https://numpy.org/doc/

## 9. Developer

Image Processing Toolkit  
Developed as an Open Source Software course project.
