# 🚨 AI-Based Smart Security System

[](https://www.python.org/)
[](https://www.google.com/search?q=LICENSE)

This project implements a multi-stage smart security system that uses **Computer Vision (OpenCV)**, **Deep Learning (TensorFlow/Keras)**, and **Speech Recognition** to accurately detect and verify authorized access. Its core function is to minimize false alarms by escalating through three verification tiers before triggering a final security alert to the owner via email.

-----

## 🚀 Project Overview and Multi-Tier Logic

The system operates as a **Security Escalation Pipeline**, performing checks in sequence. If any check passes, the system returns to a monitoring state. An alert is sent only if all checks fail.

1.  **Motion Tracking (Tier 0):** The primary trigger. It uses frame differencing (OpenCV) to detect movement in the camera feed.
2.  **Face Recognition (Tier 1):** If motion is present, a **Convolutional Neural Network (CNN)** attempts to identify known, authorized faces.
3.  **Sentence Recognition (Tier 2):** If the face is unknown, the system prompts the person to speak a pre-defined **authorized sentence**.
4.  **Security Alert (Final Action):** If both face and sentence checks fail, the system **records a 10-second video** and immediately sends it as an attachment to the owner's email.

-----

## ⚙️ Technology Stack and Dependencies

This project is built entirely in **Python** and relies on the following major libraries:

  * **Computer Vision:** `cv2` (OpenCV) for video capture, motion detection, and face detection (`haarcascade`).
  * **Deep Learning (Face Recognition):** `tensorflow` and `keras` for building, training, and running the CNN model.
  * **Data Processing:** `numpy` for image manipulation and `sklearn` for dataset splitting.
  * **Speech Recognition:** `speech_recognition` (utilizing Google Web Speech API) for voice verification.
  * **Sound:** `pygame` for playing the audio prompt before listening.
  * **Emailing:** `smtplib` and `email` for constructing and sending the multi-part email alert with the video attachment.

-----

## 💻 Getting Started

### Prerequisites

You must have **Python 3.x** installed. You will also need a **webcam** connected to your system.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPOSITORY_URL]
    cd ai-based-smart-security-system
    ```
2.  **Install the required libraries:**
    ```bash
    # Note: If 'tensorflow' install is slow, you may install specific versions.
    pip install -r requirements.txt
    ```
      * *(You will need to create a `requirements.txt` file listing all the libraries from the imports, e.g., `opencv-python`, `tensorflow`, `keras`, `speechrecognition`, `pygame`, etc.)*

### Configuration

Before running, you must configure the following:

#### 1\. Face Recognition Dataset

  * Create a directory named `dataset` in the project root.
  * Inside `dataset`, create a subdirectory for **each authorized user** (e.g., `dataset/Owner_A`, `dataset/User_B`).
  * Place multiple images (e.g., 20-50) of the authorized person inside their respective folders.

#### 2\. Email Credentials (In `main.py`)

Modify the `send_email_with_video` function in the script with your actual details:

```python
    sender_email = "your_sender_email@gmail.com" # Use an App Password if using Gmail
    sender_password = "your_app_password" 
    recipient_email = "your_recipient_email@example.com"
```

#### 3\. Authorized Passphrase (In `main.py`)

Set the secret sentence in the main execution block:

```python
    authorized_sentence = "hi i am fine" # Change this to your desired secret phrase
```

#### 4\. Sound File

  * Ensure a small sound file named **`start_beep.mp3`** is in the root directory for the Sentence Recognition module to prompt the user.

-----

## ▶️ Execution

The first time you run the script, it will automatically **load the dataset, build the CNN model, and train it** before starting the security monitor. Subsequent runs will use the saved model file (`trained_face_recognition_model.h5`).

1.  **Run the main script:**

    ```bash
    python main.py
    ```

2.  **Monitoring:** The script will first monitor for motion.

3.  **Alert:** If unauthorized access is detected, an email will be sent with the attached video file (`unauthorized_access.mp4`).

-----

## 🛠️ Model Architecture

The Face Recognition system uses a simple yet effective **Convolutional Neural Network (CNN)**:

| Layer | Type | Output Shape (100x100 input) | Activation |
| :--- | :--- | :--- | :--- |
| **1** | Conv2D (32 filters, 3x3) | (98, 98, 32) | ReLU |
| **2** | MaxPooling2D (2x2) | (49, 49, 32) | - |
| **3** | Conv2D (64 filters, 3x3) | (47, 47, 64) | ReLU |
| **4** | MaxPooling2D (2x2) | (23, 23, 64) | - |
| **5** | Flatten | (33856) | - |
| **6** | Dense (128 units) | (128) | ReLU |
| **7** | Dropout (0.5) | (128) | - |
| **8** | Dense (N classes) | (N) | Softmax |

  * **Optimizer:** Adam
  * **Loss:** Categorical Crossentropy

-----

## 🤝 Contribution

Feel free to fork the repository and submit pull requests for any improvements or bug fixes.

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE.md` file for details.
