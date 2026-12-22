# PhishAware AI

An AI-powered phishing-awareness tutor for employees that delivers fictional training scenarios, evidence-based explanations, and personalized training based on previously missed categories.

## How it works

```mermaid
flowchart TD
    U[Employee request] --> A[LangChain AI agent]
    A --> T[Training and progress tools]
    A --> R[Knowledge search tool]
    T --> P[Python grading and session state]
    R --> V[ChromaDB retrieval]
    V --> E[Relevant evidence and source IDs]
    P --> F[Personalized feedback]
    E --> F
```

The LLM understands questions and explains outcomes. Python determines whether each training answer is correct, records the score, and prioritizes topics that the employee previously missed.

## Required AE-203 components

| Component | Implementation |
| --- | --- |
| LLM | Groq GPT-OSS 20B |
| Tool Calling | Start training, submit an answer, check progress, and search knowledge |
| AI Agent | LangChain agent with conversation and session memory |
| RAG | ChromaDB and multilingual Hugging Face embeddings |
| System Evaluation | 20 manually labelled cases; comparison of semantic and hybrid retrieval |

## Technologies

Python, Google Colab, Groq API, LangChain, LangGraph, ChromaDB, Hugging Face multilingual embeddings, Pydantic, pandas and Matplotlib.

## Repository structure

```text
PhishAware_AI/
├── PhishAware_AI.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── knowledge.json
│   └── scenarios.json
└── evaluation/
    ├── golden_dataset.json
    ├── results_before.json
    ├── results_after.json
    └── summary.csv
```

## Setup and run

1. Open `PhishAware_AI.ipynb` in Google Colab.
2. Add `GROQ_API_KEY` to Colab Secrets and enable notebook access. Do not store API keys in notebook cells, output, or GitHub.
3. Run the setup, training, RAG, and agent cells in order.
4. Run the evaluation. If Groq returns `RateLimitError`, wait for the provider's retry interval and rerun the affected evaluation before exporting results. The recorded retry cell shows the successful recovery of Hybrid evaluation.
5. Run the result-selection, chart, and export cells. The notebook contains the recorded conversational demo and evaluation outputs.

Use fictional scenarios only; do not enter confidential or personally identifiable information. Recorded package versions are provided in `requirements.txt`.

## Evaluation

The final completed run used 20 manually labelled cases: 15 training decisions, two RAG questions, one missing-information test, one simulated service failure, and one basic safety test.

| Metric | Baseline | Hybrid |
| --- | ---: | ---: |
| Overall pass rate | 100% (20/20) | 100% (20/20) |
| Training decision accuracy | 100% | 100% |
| Retrieval hit rate | 100% | 100% |
| Citation validation | 100% | 100% |
| Failed cases | 0 | 0 |
| Mean test latency | 0.071 s | 0.051 s |

**Selected retrieval mode: Baseline.** Both modes tied on the defined quality measures, so the simpler mode was retained. The measured timing is from a single small experiment and does not establish a reliable latency advantage.

**Improvements and troubleshooting:** an earlier Hybrid RAG response returned a correct source ID with spaces inside the citation brackets. The citation extractor was updated to accept equivalent whitespace formatting, then both retrieval modes were re-evaluated using the same rule. Two Hybrid cases initially encountered the Groq API rate limit; after waiting for the limit to reset, Hybrid was re-evaluated successfully. The final results in `evaluation/` reflect the completed tests, not the interrupted attempt.

Estimated cost per 1,000 evaluated RAG requests: **USD 0.196385**, based on token usage and illustrative input/output prices in the notebook. This is not verified current pricing and excludes other agent calls.

A recorded agent demo also shows the employee starting a fictional training exercise, submitting an incorrect response, receiving a follow-up from the missed category, and checking the stored score. The 20-case evaluation is primarily component-level; citation validation does not prove that every claim is grounded.

## Knowledge sources

- [CISA — Phishing tip sheet](https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-Phishing-Tip-Sheet.pdf)
- [FTC — How to avoid a scam](https://consumer.ftc.gov/articles/how-avoid-scam)
- Fictional PhishAware demonstration policy

The knowledge file contains short paraphrases and a fictional policy, not official policy documents.

## Limitations and future improvements

- Fictional training only; not a live phishing-detection or email-scanning system.
- Small curated test set with only two RAG questions.
- Temporary employee sessions without production authentication or persistent storage.
- Basic safety checks; citation validation is not a complete groundedness evaluation.
- Expand multilingual independent evaluation cases, improve consistency of responses and source grounding, handle API errors more robustly, and evaluate full agent conversations.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
