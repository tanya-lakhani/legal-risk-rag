# AI-Powered Legal Risk Compliance Assistant  

This project is an AI-powered **Legal Risk Compliance Assistant** built using a Retrieval-Augmented Generation (RAG) pipeline. It analyzes lengthy contracts, retrieves the most relevant clauses, and generates structured risk assessments (category, severity, rationale, and suggestions). By combining **semantic chunking, FAISS retrieval, reranking, and Gemini LLM**, it reduces review time, improves consistency, and supports better decision-making in compliance-heavy environments.

---

## 🚀 Features  
- **Semantic Chunking:** Splits contracts into coherent legal clauses for precise retrieval.  
- **Vector-Based Retrieval:** Uses FAISS with HuggingFace embeddings for efficient similarity search.  
- **Reranking Mechanism:** Refines retrieved chunks with Gemini LLM to prioritize relevance.  
- **Structured Outputs:** Generates standardized risk analysis including:  
  - Risk Category  
  - Severity  
  - Explanation  
  - Suggested Correction  

---

## 📂 Project Workflow  
1. **Upload Contracts** – PDF support via PyMuPDF.  
2. **Preprocessing** – Semantic chunking for clause-level retrieval.  
3. **Embedding & Storage** – FAISS vector database.  
4. **Retrieval & Reranking** – Hybrid approach of similarity + LLM-based reranking.  
5. **Risk Analysis** – Outputs clear, structured legal risk summaries.  

---

## ⚙️ Tech Stack  
- Python  
- LangChain  
- FAISS (vector database)  
- HuggingFace Transformers (embeddings)  
- Google Gemini 1.5 Flash (LLM)  
- PyMuPDF (PDF text extraction)  

---

## 📊 Results & Evaluation  
- Higher retrieval precision achieved through semantic chunking and reranking.  
- Structured outputs improved interpretability for legal and compliance teams.  
- Demonstrated better alignment with legal risk queries compared to baseline retrieval.  

---

## 🔍 Limitations & Future Scope  
- Limited performance on scanned/handwritten PDFs (OCR noise).  
- Weak reasoning across multi-clause dependencies.  
- Future work:  
  - Hybrid retrieval (dense + sparse)  
  - Query refinement (HyDE, rewriting)  
  - Legal-domain fine-tuning  
  - Multilingual & multimodal document support  

---

## 📑 Dataset Reference  
Santa Cruz County Regional Transportation Commission, 2010. *Sample Contract – Shuttle Services*.  
[Sample Contract PDF](https://sccrtc.org/wp-content/uploads/2010/09/SampleContract-Shuttle.pdf)  

---

## 👩‍💻 Author  
**Tanya Lakhani**  
MSc Business Analytics, Warwick Business School  

---

## 📌 How to Run  
1. Clone this repo:  
   ```bash
   git clone https://github.com/tanya-lakhani/legal-risk-rag.git
   cd legal-risk-rag

