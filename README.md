# Local Knowledge Base RAG Chatbot

A terminal-based Retrieval-Augmented Generation (RAG) chatbot powered by a locally running Large Language Model using Ollama.

The application allows users to ask questions about information stored in local knowledge-base documents. It uses embedding-based similarity search to retrieve the most relevant document and generates contextual answers using Llama 3.1.

## 🚀 Technologies Used

- Python
- Ollama
- Llama 3.1 (8B)
- nomic-embed-text
- OpenAI Python SDK (Ollama-compatible API)
- NumPy
- Python-dotenv

## 🏗️ Architecture

User Question → Embedding Generation → Cosine Similarity Search → Relevant Document Retrieval → Llama 3.1 → Generated Answer

## ✨ Features

- Runs a chatbot through the terminal.
- Uses a locally running LLM through Ollama.
- Loads knowledge-base documents from local text files.
- Generates document and question embeddings.
- Uses cosine similarity to identify the most relevant document.
- Generates answers using retrieved document context.
- Uses local models without requiring a paid LLM API.

## 📂 Project Structure

```text
local-knowledge-base-rag/
│
├── knowledge/
│   ├── machine_learning.txt
│   ├── mysql.txt
│   ├── python.txt
│   └── weather.txt
│
├── RAG.py
├── retriever.py
├── similarity.py
├── test_embedding.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Prerequisites

- Python 3.10+
- Ollama installed
- Llama 3.1 model
- nomic-embed-text embedding model

## 🔧 Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd local-knowledge-base-rag
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download Ollama models

```bash
ollama pull llama3.1:8b
ollama pull nomic-embed-text
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
BASE_URL=http://localhost:11434/v1
API_KEY=ollama
MODEL=llama3.1:8b
```

### 5. Run the application

Make sure Ollama is running, then execute:

```bash
python RAG.py
```
## Project Demo

![RAG Chatbot Demo](screenshots/demo.png)

## 💬 Usage

Ask questions related to the information available in the knowledge base.

Type `quit` to exit the chatbot.

## 🔮 Future Improvements

- Implement document chunking.
- Add a persistent vector database such as ChromaDB or FAISS.
- Support PDF and DOCX documents.
- Retrieve multiple relevant chunks instead of a single document.
- Add source attribution to generated answers.
- Improve retrieval accuracy and error handling.

## 👨‍💻 Author

Developed as a hands-on Generative AI and Retrieval-Augmented Generation learning project.
