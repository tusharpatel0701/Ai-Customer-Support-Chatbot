<div align="center">

# 🛍️ ShopEase AI Customer Support

### A RAG-powered support chatbot that answers customer questions strictly from company policy documents.

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-2.1-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_DB-000000?style=for-the-badge&logo=pinecone&logoColor=white)

</div>

---

## ✨ Overview

**ShopEase AI Customer Support** is an end-to-end **Retrieval-Augmented Generation (RAG)** application built with **Spring Boot** and **Spring AI**.

Instead of letting an LLM guess, the bot first searches ShopEase's own policy PDFs (returns, refunds, shipping, warranty and more), retrieves the most relevant passages, and then asks **Gemini** to answer *only* from that context. If the answer isn't in the documents, it says so, so **no hallucinated policies, fees or deadlines**.


<img src="docs/demo.png" alt="ShopEase AI Customer Support chat UI" width="700">

---

## 🎯 Features

- 🔎 **Semantic search over PDFs**: policies are chunked, embedded and stored in Pinecone
- 🧠 **Grounded answers**: responses come only from retrieved company documents
- 🚫 **Graceful fallback**: clear "I don't have that information" reply when the docs don't cover a question
- 🗣️ **Hinglish + English support**: replies match the customer's language and style
- 🛡️ **Production-style prompt**: role, source-of-truth rules, tone, formatting, safety limits and prompt-injection guard
- 🍎 **Clean iMessage-style UI**: distinct user and bot bubbles, typing indicator, word-by-word reveal, dark mode
- 💬 **Quick-question chips**, copy button, 👍/👎 feedback and a retry on errors
- 📚 **10 knowledge-base PDFs** covering the full customer journey

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Ingestion["📥 Ingestion (on app startup)"]
        A[Policy PDFs] --> B[PagePdfDocumentReader]
        B --> C[TokenTextSplitter<br/>300 tokens]
        C --> D[Gemini Embeddings<br/>gemini-embedding-001 · 1024 dim]
        D --> E[(Pinecone<br/>namespace: policies)]
    end

    subgraph Query["💬 Query flow"]
        U[Customer] -->|question| F[Chat UI]
        F -->|GET /api/v1/query| G[ChatbotController]
        G --> H[ChatbotService]
        H -->|similarity search · top 4| E
        E -->|relevant chunks| H
        H -->|system prompt + context + question| I[Gemini 2.5 Flash]
        I -->|grounded answer| F
    end
```

### How it works

1. **Load**: on startup, every PDF in `resources/knowledge/` is read page by page.
2. **Chunk**: pages are split into ~300-token chunks with `TokenTextSplitter`.
3. **Embed and store**: chunks are embedded with `gemini-embedding-001` (1024 dimensions) and saved in a Pinecone index.
4. **Retrieve**: for each question, the **top 4** most similar chunks are fetched using cosine similarity.
5. **Generate**: the chunks are injected into a structured system prompt and Gemini answers at a low temperature (`0.2`) to stay factual.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.2, Spring Web MVC |
| AI framework | Spring AI 2.1 (`ChatClient`, `VectorStore`) |
| LLM | Google Gemini 2.5 Flash |
| Embeddings | Gemini `gemini-embedding-001` (1024 dim) |
| Vector database | Pinecone (serverless, cosine) |
| Document parsing | Spring AI PDF Document Reader |
| Frontend | Vanilla HTML, CSS and JavaScript (no framework) |
| Build tool | Maven |

---

## 📚 Knowledge Base

The bot is trained on 10 policy documents under `src/main/resources/knowledge/`:

| # | Document |
|---|---|
| 01 | Return and Replacement Policy |
| 02 | Refund Policy |
| 03 | Shipping and Delivery Policy |
| 04 | Order Cancellation Policy |
| 05 | Payment Methods and Offers |
| 06 | Warranty and Product Support Policy |
| 07 | General Customer FAQ |
| 08 | Privacy Policy |
| 09 | Terms and Conditions |
| 10 | Support Contact and Escalation Guide |

> Want to use your own company data? Just drop your PDFs into this folder and restart the app.

---

## 📁 Project Structure

```
aicustomersupport/
├── create_index.py                      # One-time script to create the Pinecone index
├── pom.xml
└── src/main/
    ├── java/com/tushar/aicustomersupport/
    │   ├── AicustomersupportApplication.java
    │   ├── ChatbotController.java       # REST endpoint: GET /api/v1/query
    │   └── ChatbotService.java          # Ingestion + retrieval + prompt + LLM call
    └── resources/
        ├── application.properties       # Gemini and Pinecone configuration
        ├── knowledge/                   # 10 policy PDFs (the knowledge base)
        └── static/index.html            # Chat UI
```

---

## 🚀 Getting Started

### Prerequisites

- **JDK 25**
- **Maven** (or use the included `./mvnw`)
- A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/)
- A **Pinecone API key** from [Pinecone](https://www.pinecone.io/)
- **Python 3** (only for the one-time index creation)

### 1. Clone the repository

```bash
git clone https://github.com/tusharpatel0701/aicustomersupport.git
cd aicustomersupport
```

### 2. Set environment variables

**macOS / Linux**
```bash
export GEMINI_API_KEY="your_gemini_api_key"
export PINECONE_API_KEY="your_pinecone_api_key"
```

**Windows (PowerShell)**
```powershell
setx GEMINI_API_KEY "your_gemini_api_key"
setx PINECONE_API_KEY "your_pinecone_api_key"
```

### 3. Create the Pinecone index (one time)

```bash
pip install pinecone
python create_index.py
```

This creates a serverless index named `shop-support` with **1024 dimensions** and **cosine** similarity.

### 4. Run the application

```bash
./mvnw spring-boot:run
```

On startup the app reads the PDFs, embeds them and stores them in Pinecone.

### 5. Open the chat

Visit **http://localhost:8080/index.html** and start asking questions.

---

## 🔌 API Reference

### `GET /api/v1/query`

| Param | Type | Description |
|---|---|---|
| `question` | string | The customer's question |

**Example**
```bash
curl "http://localhost:8080/api/v1/query?question=What%20is%20the%20return%20window%20for%20electronics%3F"
```

**Response**
```json
{
  "answer": "Your answer, grounded in the ShopEase policy documents."
}
```

---

## 🧠 Prompt Engineering

The system prompt follows a structured, production-style layout:

| Section | Purpose |
|---|---|
| **Role** | Defines the bot as the official ShopEase assistant |
| **Source of truth** | Answer only from retrieved documents; never invent numbers, fees or links |
| **Fallback** | Fixed reply when the answer is missing; partial answers are flagged |
| **Language** | Matches the customer's language (English / Hinglish) |
| **Tone and style** | Short, polite, direct answers with bullets for multi-step flows |
| **Formatting** | Plain text with light markdown only |
| **Safety and limits** | No sensitive data (OTP, CVV), no promises of refunds, ignores prompt-injection attempts |

The customer's question is sent as a separate **user message**, not mixed into the system prompt, which reduces prompt-injection risk.

---

## 🎨 UI Highlights

- iMessage-inspired design with a **blue bubble for the user** and a **grey bubble for the bot**
- Blurred glass header and a pill-shaped input with a round send button
- Typing animation with rotating status lines, then a smooth word-by-word reveal of the answer
- Automatic **dark mode** and reduced-motion support
- Fully responsive for mobile and desktop

---

## 🗺️ Roadmap

- [ ] Ingest documents only once (skip re-embedding on every restart)
- [ ] Conversation memory for multi-turn follow-ups
- [ ] Source citations (show which document an answer came from)
- [ ] Streaming responses (SSE)
- [ ] Docker and docker-compose setup
- [ ] Admin panel to upload new policy PDFs
- [ ] Unit and integration tests for the RAG pipeline

---

## 👨‍💻 Author

**Tushar Patel**
B.Tech CSE (Data Science) · BSc Data Science and Applications, IIT Madras
Smart India Hackathon 2025 Grand Finalist

[![GitHub](https://img.shields.io/badge/GitHub-tusharpatel0701-181717?style=flat&logo=github)](https://github.com/tusharpatel0701)

---

<div align="center">

If you found this project useful, please consider giving it a ⭐

</div>
