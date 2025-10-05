# Contributing to Network Engineer Python Cookbook

We welcome and appreciate your contributions to expand this cookbook with more useful recipes for network engineers! By contributing, you help build a valuable resource for the community.

Please take a moment to review this document before submitting your contributions.

## How to Contribute

### 1. Fork the Repository

First, fork this repository to your own GitHub account. This creates a copy of the project that you can freely modify.

### 2. Clone Your Fork

Clone your forked repository to your local machine:

```bash
git clone https://github.com/YOUR_USERNAME/network-engineer-python-cookbook.git
cd network-engineer-python-cookbook
```

### 3. Create a New Branch

Create a new branch for your changes. This keeps your work organized and separate from the main branch:

```bash
git checkout -b feature/add-new-recipe
```

### 4. Add Your Recipe

We are looking for contributions of new Python scripts (recipes) that solve common problems faced by network engineers. Each recipe should:

*   **Be self-contained:** Ideally, each script should perform a single, well-defined task.
*   **Be placed in the most appropriate category:** If a suitable category doesn't exist, suggest a new one.
*   **Have its own directory:** Create a new directory for your script under the relevant category (e.g., `scripts/device_backup/your_script_name/`).
*   **Include a `README.md`:** This file is crucial and should contain:
    *   A clear description of the script's purpose.
    *   Prerequisites (e.g., Python version, specific libraries).
    *   Installation instructions for dependencies (`pip install -r requirements.txt`).
    *   Detailed usage examples.
    *   Explanation of the core logic (optional, but helpful for learning).
    *   Potential enhancements or advanced topics.
*   **Include a `requirements.txt`:** List all Python dependencies required by your script.
*   **Be well-commented:** Explain complex parts of the code.
*   **Follow Python best practices:** Adhere to PEP 8 guidelines for code style.
*   **Handle errors gracefully:** Implement basic error handling.

### 5. Commit Your Changes

Commit your changes with a clear and descriptive commit message. Use a conventional commit style if possible (e.g., `feat: Add recipe for Cisco IOS device backup`).

```bash
git add .
git commit -m "feat: Add [Description of your recipe]"
```

### 6. Push to Your Fork

Push your changes to your forked repository on GitHub:

```bash
git push origin feature/add-new-recipe
```

### 7. Create a Pull Request

Go to the original `network-engineer-python-cookbook` repository on GitHub. You should see a prompt to create a new pull request from your recently pushed branch. Fill out the pull request template with relevant information, explaining your changes and why they should be included.

## Review Process

All pull requests will be reviewed by the maintainers. We may suggest changes or ask for clarification. Once approved, your recipe will be merged into the cookbook.

Thank you for contributing to the Network Engineer Python Cookbook!
