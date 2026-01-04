## Overview

**Visco (Visual copilot)** is an intelligent GUI automation agent that enables autonomous interaction with graphical user interfaces across mobile and desktop platforms. It can understand screen content, plan actions, and execute multi-step workflows to accomplish complex tasks.

> 📢 **Note**: Research paper and codes will be open-source in early months.

## Evaluation

🎉 Visco achives **88.8 SR** on the dynamic benchmark **Android World**, which contains diverse tasks across various Android applications. Details could be found in `android_world_eval/`.

## Key Features

- **Multi-Agent Collaboration**: Planner, Worker, Reflection, and Grounding agents work together for robust task execution
- **Reflection-Guided Execution**: Monitors trajectories, detects loops/errors, and provides corrective feedback for self-recovery
- **Cross-Platform Support**: Works on both mobile (Android) and desktop (macOS, Linux, Windows) environments
- **Vision-Language Understanding**: Analyzes screenshots to understand UI state and context
- **Working Memory System**: Maintains long-term memory for information retention across navigation steps
- **Dynamic Replanning**: Revises high-level plans when execution reveals the original plan is flawed

## Core Components

| Component | Description |
|-----------|-------------|
| **Planner Agent** | Generates high-level task decomposition |
| **Worker Agent** | Executes step-by-step actions based on screen observation |
| **Reflection Agent** | Monitors progress, detects errors, and provides corrective feedback |
| **Grounding Agent** | Translates natural language to executable UI operations |

## Use Cases

- **Mobile Automation**: Automate Android apps for testing, data entry, or repetitive tasks
- **Desktop Automation**: Control desktop applications for workflow automation
- **Cross-App Workflows**: Execute tasks spanning multiple applications
- **Information Extraction**: Read and extract data from GUI screens

## Getting Started

*Detailed setup instructions and API documentation will be available upon open-source release.*

## Citation

*Citation information will be available with the research paper release.*

---

**Research paper and codes will be open-source in early months. Stay tuned for updates!**
