# ID & Passport Photo Generator

A lightweight, fully client-side web application for generating print-ready 10x15 cm photo sheets for official documents. This tool is specifically tailored for Polish ID cards (Dowód osobisty) and Passports, formatting images to the required 35×45 mm dimensions.

## Features

* **Standardized Dimensions:** Automatically crops and sizes photos to the official 35×45 mm requirement for both ID cards and passports.
* **Interactive Cropping Tool:** Includes an intuitive drag-and-zoom interface with visual guides for proper head and chin alignment.
* **Quality Assurance:** Built-in resolution checking warns you if the applied zoom level will result in a blurry print.
* **Smart Layout Calculation:** Automatically calculates the maximum number of photos that can fit on a standard 10x15 cm photographic sheet depending on your settings.
* **Customizable Print Settings:**
    * Choose between standard (300 DPI) or high-quality (600 DPI) resolution.
    * Toggle crop marks (hairlines, corner marks, or none) for easier cutting.
    * Optional 2 mm gap between photos to simplify scissor work.
* **Export Options:** Export the generated sheet as a PNG file or print it directly from the browser.
* **100% Privacy-Focused:** The application runs entirely locally in your browser. No images are ever uploaded or sent to any server.

## How to Use

1.  **Select Document Type:** Choose between an ID card or a Passport to see the specific government requirements.
2.  **Upload a Photo:** Select an image from your local drive.
3.  **Adjust and Crop:** Drag the image and use the zoom slider to align the subject's face within the provided guidelines (top of head and chin). Ensure the face takes up about 70–80% of the frame.
4.  **Configure Output:** Set your preferred DPI, crop marks, and spacing.
5.  **Generate:** Click the primary button to generate the print sheet.
6.  **Download/Print:** Download the `.png` file to take to a photo lab, or print it directly at home on 10x15 cm photo paper at 100% scale.

## Technical Details

This project is built as a single-file web application for maximum portability and simplicity:
* **HTML5** for structure and the Canvas API for image rendering and layout generation.
* **CSS3** for a clean, responsive, and printable UI.
* **Vanilla JavaScript** for all logic, image manipulation, and calculations without any external dependencies.

## Important Note on Official Requirements

While this tool helps format and arrange your photos, the source image must still meet official government requirements (e.g., uniform white background, natural facial expression, even lighting, sharp focus).
