# Local LLM Agents with Ollama and vLLM

This project demonstrates how to run large language models locally using two different backends, Ollama and vLLM. Both engines are hosted on the same machine to show differences in setup, speed, and performance.

## Overview

Ollama is a lightweight local engine that makes it easy to run quantized models on low VRAM systems.  
vLLM is a high performance inference server that offers an OpenAI compatible API and supports efficient batching and memory management.

## Features

1. Simple comparison between Ollama and vLLM  
2. OpenAI compatible client setup  
3. Example translation and chat workflows  
4. Basic throughput and latency testing  

## Project Structure

```
project_folder/
│
├── app.py                # Main script for model testing
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
└── .gitignore            # Ignored files and folders
```

## Prerequisites

Before starting, ensure you have the following installed on your system:

1. Python 3.10 or higher  
2. Git  
3. Ollama installed locally  
4. vLLM installed inside WSL or any Linux environment  

## Setup Instructions

### Step 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### Step 2. Create and Activate a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate   # On Windows
source venv/bin/activate   # On Linux or macOS
```

### Step 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4. Start Ollama
```bash
ollama serve
ollama pull phi3:mini
```

(Optional OpenAI style endpoint using LiteLLM)
```bash
pip install litellm
litellm --model ollama/phi3:mini --port 9000
```

### Step 5. Start vLLM
Run inside WSL or Linux terminal
```bash
python -m vllm.entrypoints.openai.api_server   --model Qwen/Qwen2.5-1.5B-Instruct   --host 0.0.0.0   --port 8000   --gpu-memory-utilization 0.7   --max-model-len 1024   --swap-space 0.5
```

## Example Python Script
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

model = ChatOpenAI(
    model="Qwen/Qwen2.5-1.5B-Instruct",
    openai_api_key="EMPTY",
    openai_api_base="http://localhost:8000/v1",
    temperature=0
)

Messages = ChatPromptTemplate.from_messages([
    ("system", "Translate {input_language} to {output_language}."),
    ("human", "{input}")
])

cx = {"input_language": "English", "output_language": "French", "input": "Good morning! God bless you"}
response = model.invoke(Messages.invoke(cx))
print(response.content)
```

## Notes

- Do not commit model weights or large data files to GitHub.  
- The .gitignore file already includes common exclusions for Python projects.  
- Use small or quantized models when working on limited GPU memory.  
- vLLM works best on 8 GB or higher GPUs, while Ollama supports smaller setups easily.  

## License

This project is open source and free for educational and experimental use.
