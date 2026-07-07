# Real-Time CLI System Monitor

A terminal-based performance dashboard built entirely with native JavaScript and Node.js. It streams hardware usage statistics without requiring third-party libraries or external dependencies.

## 🚀 Getting Started

### Prerequisites
* Ensure you have [Node.js](https://nodejs.org) installed on your machine.

### Running the App
1. Clone this repository or download the `index.js` file.
2. Open your terminal inside the project directory.
3. Run the application execution command:
   ```bash
   node index.js
   ```

## ✨ Features
* **Zero Dependencies:** Relies entirely on built-in Node.js `os` and `process` modules.
* **Live Updates:** Re-calculates and renders fresh stats every 2 seconds.
* **Visual Progress Bars:** Dynamically changes progress bar colors (Green, Yellow, Red) depending on current memory stress thresholds.
* **Hardware Overview:** Tracks processor models, core counts, memory usage benchmarks, system load averages, and runtime durations.

## 📁 Repository Structure
```text
├── index.js      # Core application logic and interface manager
└── README.md     # Project setup and user guide documentation
```




