# 💼 Investment Banking Chatbot using RAG

An AI-powered **Retrieval-Augmented Generation (RAG)** chatbot designed to answer investment banking and financial queries by retrieving relevant information from documents and generating context-aware responses using NLP and Large Language Models.

---

## 🚀 Overview

The Investment Banking Chatbot is built to simplify access to investment banking knowledge. Instead of relying solely on a language model, it retrieves relevant information from financial documents and uses it to generate accurate, context-aware responses.

This project demonstrates the practical implementation of **Retrieval-Augmented Generation (RAG)** using Python, Flask, Sentence Transformers, and GPT-2.

---

## ✨ Features

- 📄 PDF-based knowledge retrieval
- 🤖 Context-aware AI responses using RAG
- 🔍 Semantic search with Sentence Transformers
- 💬 Interactive chatbot interface
- ⚡ Fast and accurate financial query answering
- 🌐 Simple web interface built with HTML, CSS & JavaScript

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### AI / NLP
- Sentence Transformers
- Hugging Face Transformers
- GPT-2
- PyTorch

### Document Processing
- PyMuPDF (fitz)

---

## 🏗️ Project Architecture

```
User Query
     │
     ▼
Frontend (HTML/CSS/JS)
     │
     ▼
Flask Backend
     │
     ▼
PDF Text Extraction (PyMuPDF)
     │
     ▼
Sentence Embeddings
     │
     ▼
Similarity Search
     │
     ▼
GPT-2 Response Generation
     │
     ▼
Answer Returned to User
```

---

## 🎯 How It Works

1. User enters a financial question.
2. The chatbot extracts relevant text from the knowledge base.
3. Sentence embeddings are generated.
4. Semantic similarity identifies the most relevant context.
5. GPT-2 generates a context-aware response.
6. The answer is displayed on the web interface.

---

## 🔮 Future Improvements

- Integrate OpenAI or Llama models
- Real-time stock market API integration
- Voice-enabled chatbot
- User authentication
- Conversation history
- Support multiple financial document formats
- Cloud deployment on AWS

---

## 📚 References

- Flask
- Hugging Face Transformers
- Sentence Transformers
- PyMuPDF
- Retrieval-Augmented Generation (RAG)
