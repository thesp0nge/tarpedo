# Tarpedo - Scan locally, report centrally. Target vulnerabilities in your offline NPM archives

Tarpedo is a security tool for offline NPM workflows. It scans local .tgz package archives, finds known vulnerabilities, and generates clear, aggregated reports. It's perfect for securing air-gapped environments and managing your software supply chain by turning audit data into actionable intelligence.

## 🎯 Key Features

📦 Bulk Auditing: Scans all .tgz archives in a directory by default.

🎯 Targeted Scans: Option to scan a single, specific .tgz archive.

📊 Comprehensive Reports: Generates three distinct reports:

  1. A high-level summary (.txt).
  2. A detailed, human-readable Markdown report (.md).
  3. Raw, structured data (.csv).

⚡ Report-Only Mode: Re-generates reports from existing logs without re-scanning.

🛡️ Self-Contained: A single, portable Bash script with minimal dependencies.

## ⚙️ Prerequisites

Before you begin, ensure you have the following installed on your system:

Node.js and npm: Required to run npm audit.

Bash: The script is designed to run in a Bash environment.

Standard Unix Tools: awk, sort, cut, mktemp, and tar. (Typically pre-installed on Linux and macOS).

Of course. Here is the content formatted in Markdown.



🚀 Getting Started

1. Clone the Repository (or download the script):

``` Bash

git clone <your-repo-url>
cd tarpedo
```

2. Make it Executable

``` bash
chmod +x tarpedo.sh
```

3. Place Your Archives
 
Move the .tgz archives you want to audit into the same directory as the script.

# 📖 Usage
Tarpedo is a command-line tool with several modes of operation.

1. Full Scan & Report (Default)
This will scan all .tgz archives in the current directory and then generate the reports.
