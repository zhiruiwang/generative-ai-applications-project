# Generative AI Applications

**Project 5 – Implementation of Generative Models and Responsible Innovation**

A character-level Transformer model for **mystery and crime-style narrative text generation**, trained on the [AlekseyKorshuk/mystery-crime-books](https://huggingface.co/datasets/AlekseyKorshuk/mystery-crime-books) dataset from Hugging Face.

---

## What’s in this repo

| File / folder | Description |
|---------------|-------------|
| `generative_model.ipynb` | Main notebook: load data → train model → evaluate (perplexity) → generate samples |
| `Generative_AI_Analysis_Report.pdf` | PDF export of the report |
| `requirements.txt` | Python dependencies (PyTorch, Jupyter, datasets, etc.) |

---

## Quick start

1. **Clone and enter the repo**
   ```bash
   cd generative-ai-applications
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook generative_model.ipynb
   ```
   Run all cells in order for the full pipeline: data load → preprocessing → training → evaluation → generation.

---

## Model and data

- **Model:** Decoder-only Transformer (GPT-style), character-level, 2 layers, 4 heads, 96 embedding dim, 128-character context.
- **Training:** AdamW, cross-entropy loss, 90/10 train/validation split, early stopping (patience 2), best checkpoint by validation perplexity.
- **Data:** First 30 books from the dataset, 50k characters per book, header/email-like lines filtered out. Vocabulary = all unique characters in the corpus.

---

## Evaluation

- **Quantitative:** Validation perplexity on the held-out 10%.
- **Qualitative:** Three generated samples (different temperatures), with excerpts and discussion of strengths and failure cases (e.g. repetition, incoherence).

---

## License and attribution

- Dataset: [AlekseyKorshuk/mystery-crime-books](https://huggingface.co/datasets/AlekseyKorshuk/mystery-crime-books) on Hugging Face. 
- Project for educational (capstone) use only.
