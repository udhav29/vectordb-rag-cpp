# VectorDB: Semantic Search & RAG Engine in C++

## Overview

VectorDB is a C++-based semantic search engine that demonstrates how modern vector databases work internally. The project implements multiple nearest-neighbor search algorithms and integrates a Retrieval-Augmented Generation (RAG) pipeline using local LLMs through Ollama.

The application provides an interactive web interface for indexing, searching, visualizing, and querying vector embeddings.

---

## Features

### Search Algorithms

* HNSW (Hierarchical Navigable Small World)
* KD-Tree Search
* Brute Force Search

### Distance Metrics

* Cosine Similarity
* Euclidean Distance
* Manhattan Distance

### Vector Search

* Semantic similarity search
* k-Nearest Neighbor (k-NN) retrieval
* Real-time indexing and querying

### Retrieval-Augmented Generation (RAG)

* Local embedding generation using Ollama
* Document indexing and retrieval
* Context-aware question answering

### Visualization

* Interactive web interface
* Vector space visualization
* Search result comparison across algorithms

---

## Technology Stack

* C++17
* CPP-HTTPLIB
* HTML/CSS/JavaScript
* Ollama
* HNSW Graph Indexing
* KD-Tree Data Structure

---

## Project Architecture

User Query
↓
Embedding Generation
↓
Vector Index Search
↓
Nearest Neighbor Retrieval
↓
Context Selection
↓
LLM Response Generation

---

## Getting Started

### Prerequisites

* GCC / G++
* Ollama
* Windows/Linux Environment

### Compile

```bash
g++ -std=c++17 -O2 main.cpp -o db.exe -lws2_32
```

### Run

```bash
db.exe
```

Open:

```text
http://localhost:8080
```

---

## Learning Outcomes

This project helped in understanding:

* Vector Databases
* Approximate Nearest Neighbor Search
* HNSW Graph Structures
* KD-Tree Indexing
* Embedding-Based Retrieval
* Retrieval-Augmented Generation (RAG)
* Local LLM Integration

---

## Future Enhancements

* PDF and DOCX document ingestion
* Authentication and user management
* Hybrid keyword + vector search
* Docker deployment
* Cloud hosting support
* Search performance benchmarking dashboard

---

