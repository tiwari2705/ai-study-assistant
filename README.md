# AI Study Assistant — Powered by Endee

An AI-powered study assistant that lets you upload notes and ask questions about them. Built using [Endee](https://github.com/endee-io/endee) as the vector database, `sentence-transformers` for semantic embeddings, and Groq (LLaMA 3) as the LLM.

---

## Project Overview

This project demonstrates a **RAG (Retrieval Augmented Generation)** pipeline where:

1. You paste your study notes into the UI
2. The backend encodes them into vector embeddings using `all-MiniLM-L6-v2`
3. When you ask a question, the most semantically relevant note is retrieved
4. That context is passed to LLaMA 3 via Groq to generate a grounded answer

Endee serves as the high-performance vector store powering the semantic search layer.

---

## System Design

```
Frontend (HTML/CSS/JS)
        |
        | HTTP (REST)
        v
Flask Backend (Python)
   ├── /upload  →  Encode text → Store embedding (rag.py)
   └── /ask     →  Encode query → Semantic search → Groq LLM → Answer
        |
        v
   sentence-transformers (all-MiniLM-L6-v2)
        |
        v
   Endee Vector DB (via Docker on port 8080)
        |
        v
   Groq API (LLaMA 3 — llama3-8b-8192)
```

---

## How Endee Is Used

Endee is the vector database that stores and retrieves document embeddings. It runs locally via Docker and exposes a REST API on port `8080`. The RAG pipeline uses Endee for:

- Storing dense vector embeddings of uploaded notes
- Performing fast approximate nearest-neighbor (ANN) search to find the most relevant context for a given query

---

## Tech Stack

| Layer | Technology |
|---|---|
| Vector DB | Endee (self-hosted via Docker) |
| Embeddings | sentence-transformers `all-MiniLM-L6-v2` |
| LLM | LLaMA 3 8B via Groq API |
| Backend | Python, Flask |
| Frontend | HTML, CSS, Vanilla JS |

---

## Setup & Running

### Prerequisites

- Python 3.10+
- Docker Desktop
- A free Groq API key from [https://console.groq.com/keys](https://console.groq.com/keys)

---

### 1. Fork & Clone

```bash
# Star and fork https://github.com/endee-io/endee first, then:
git clone https://github.com/YOUR_USERNAME/endee.git
cd endee
```

### 2. Start Endee Vector DB

```bash
docker-compose up -d
```

Endee will be running at `http://localhost:8080`.

### 3. Set Up the Backend

```bash
cd backend
pip install -r requirements.txt
```

Create your `.env` file:

```bash
# Windows
python -c "open('.env','w').write('GROQ_API_KEY=your_groq_key_here\nFLASK_DEBUG=false\nALLOWED_ORIGINS=http://127.0.0.1:5500,http://localhost:5500\n')"

# Mac/Linux
cp .env.example .env
```

Edit `backend/.env` and replace `your_groq_key_here` with your actual Groq key (starts with `gsk_`).

### 4. Run the Backend

```bash
python app.py
```

Flask starts at `http://127.0.0.1:5000`

### 5. Open the Frontend

Open `frontend/index.html` directly in your browser. No server needed.

---

## Usage

1. Paste your study notes into the **Upload Notes** textarea and click **Upload**
2. Type a question in the **Ask Question** field and click **Ask**
3. The assistant retrieves the most relevant note and answers using LLaMA 3

---

## Environment Variables

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Your Groq API key (required) |
| `FLASK_DEBUG` | Set to `true` for debug mode (default: `false`) |
| `ALLOWED_ORIGINS` | Comma-separated allowed CORS origins |

---

## Project Structure

```
endee/
├── backend/
│   ├── app.py          # Flask API server
│   ├── rag.py          # Embedding + semantic search logic
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── index.html      # UI
│   ├── script.js       # Fetch calls to backend
│   └── style.css
├── src/                # Endee C++ vector DB source
├── docker-compose.yml  # Runs Endee locally
└── README.md
```

---

## License

See [LICENSE](LICENSE).
