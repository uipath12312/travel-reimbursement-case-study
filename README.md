# Travel reimbursement case study

Both notebooks review the same five sample claims. Each one includes the data, policy checks, dashboard and JSON results.

## 1. Local model with Ollama

[View on GitHub](case%20study%20local.ipynb) · [Open in Colab](https://colab.research.google.com/github/uipath12312/travel-reimbursement-case-study/blob/main/case%20study%20local.ipynb)

1. Download `case study local.ipynb`. Install Python 3.10 or later and [Ollama](https://ollama.com/download). Start Ollama.
2. Open a terminal in the download folder and run the following commands.

   ```sh
   ollama pull qwen3:8b
   python -m pip install jupyterlab
   python -m jupyterlab
   ```

3. Open the notebook in JupyterLab and select **Run → Run All Cells**.

In a standard hosted Colab session, this notebook runs the Python rules only. Use JupyterLab on the same computer as Ollama for the local model.

## 2. Online model

[View on GitHub](case%20study.ipynb) · [Open in Colab](https://colab.research.google.com/github/uipath12312/travel-reimbursement-case-study/blob/main/case%20study.ipynb)

1. Open the Colab link and sign in if prompted.
2. Choose **Runtime → Run all**. The default demo uses AI Horde without a personal API key. Use mock data only because volunteer servers process the requests.

For Gemini, set `GEMINI_API_KEY` in your environment before launching JupyterLab and run the online notebook there. Keep your key out of the notebook.

## Results

The dashboard shows **USD 1,950 approved**, **USD 480 deducted** and **USD 3,220 pending**. Expand **Why?** for each decision. The last cell prints the five results as JSON.

If you see **rules only**, Python completed the policy checks without a model response.
