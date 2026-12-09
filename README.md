# Smart Face Detection

A real-time face, eye and smile detection project using Python and OpenCV.
It uses the webcam and Haar cascade classifiers.

# Features
- Detects faces and draws a green box around them
- Shows "Eyes Detected" when eyes are found
- Shows "Smiling" when a smile is found
- Press `q` to quit

# Requirements
- Python 3
- OpenCV 4.x

Install OpenCV:

    pip install opencv-python==4.11.0.86

## Files
- face_detects.py - main program
- haarcascade_frontalface_default.xml - face detection
- haarcascade_eye.xml - eye detection
- haarcascade_smile.xml - smile detection

The cascade files come from the OpenCV repository:
https://github.com/opencv/opencv/tree/master/data/haarcascades

## How to run

    python face_detects.py

Make sure the three .xml files are in the same folder as the Python file.

## Tips
- Use good lighting and face the camera directly.
- If smile detection is too sensitive or misses too much, change the last number in the smile `detectMultiScale` line.