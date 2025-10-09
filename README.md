
# 🪐 A Tiny Universe in CSS

## Animated Solar System Model

[](https://www.google.com/search?q=https://github.com/vivu22/A-Tiny-Universe-in-CSS)
[](https://opensource.org/licenses/MIT)
[](https://developer.mozilla.org/en-US/docs/Web/HTML)
[](https://developer.mozilla.org/en-US/docs/Web/CSS)

This repository showcases a simple, yet engaging, visual simulation of the **Earth and Moon orbiting the Sun**, built entirely using **HTML** and **Pure CSS**. It demonstrates how to achieve continuous, complex motion using CSS animations and creative element positioning.

-----

## ✨ Key Features

  * **Sun:** A central, glowing yellow sphere created with a circular shape and a bright `box-shadow` effect.
  * **Earth's Orbit:** A large, slowly rotating circular path (simulating one year).
  * **Moon's Orbit:** A smaller, faster-rotating orbit nested within the Earth's path (simulating one month).
  * **Pure CSS Animation:** All motion is driven by the CSS **`@keyframes`** rule and **`transform: rotate()`**, requiring absolutely no JavaScript.
  * **Labels Stay Upright:** The planet labels (`Earth` and `Moon`) use a clever **counter-rotation** keyframe to keep them readable while their parent orbits spin.

-----

## 💻 How It Works (The CSS Magic)

The animation relies on two main concepts:

1.  **Border Orbits:** The orbital paths (`.earth`, `.moon`) are created by making a large, circular element with a visible border on only one side.
2.  **Nested Rotation:**
      * The **Earth's orbit** rotates around the Sun.
      * The **Moon's orbit** is positioned **inside** the Earth's element. This means when the Earth element rotates, the Moon's orbit naturally revolves around the Sun with it, while its own separate, faster rotation simulates the lunar cycle around the Earth.

-----

## 🚀 Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/vivu22/A-Tiny-Universe-in-CSS.git
    ```
2.  **Navigate to the folder:**
    ```bash
    cd A-Tiny-Universe-in-CSS
    ```
3.  Open the **`index.html`** file in your web browser to see the animation run instantly\!

-----

## 🔗 Demo Screenshot
<img width="1918" height="1076" alt="Screenshot 2025-10-08 122837" src="https://github.com/user-attachments/assets/564fcffc-04f3-470e-9546-3ececa247431" />


-----

## 👤 Author

  * **vivu22** - [https://github.com/vivu22](https://www.google.com/search?q=https://github.com/vivu22)

-----

