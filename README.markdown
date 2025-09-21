# LangChain with Chroma Vector Database

## Overview

This notebook (`langchain_chroma.ipynb`) demonstrates how to use **Chroma** as a vector database in conjunction with **LangChain**. It covers the following key functionalities:

- Creating `Document` objects with associated metadata
- Building a Chroma vectorstore using `OpenAIEmbeddings`
- Performing operations like adding, updating, deleting, and viewing documents
- Running similarity searches and applying metadata filtering

## Requirements

To run the notebook, install the required Python packages using the following command:

```bash
pip install langchain chromadb openai tiktoken pypdf langchain_openai langchain-community python-dotenv
```

## Setup

1. **Create a `.env` file** in the same directory as the notebook with your OpenAI API key:

   ```
   OPENAI_API_KEY=sk-xxxx
   ```

   Replace `sk-xxxx` with your actual OpenAI API key.

2. **Start Jupyter Notebook**:

   ```bash
   jupyter notebook
   ```

3. Open the `langchain_chroma.ipynb` notebook in the Jupyter interface.

4. Run the cells in the notebook sequentially to execute the code.

## Expected Output

- The `similarity_search` function will return the top-k most relevant documents based on the query.
- You can observe how the `update_document` and `delete` operations modify the vectorstore.
- The Chroma vectorstore is persisted in the `my_chroma_db/` directory.

## Notes

- Ensure you have a valid OpenAI API key to use `OpenAIEmbeddings`.
- The notebook assumes you have a working internet connection for API calls.
- The persisted vectorstore (`my_chroma_db/`) can be reused across sessions.