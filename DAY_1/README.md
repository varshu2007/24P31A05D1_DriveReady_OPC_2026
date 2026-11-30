# Agentic AI -- Day 1

This notebook introduces the basic setup for using a Large Language
Model (LLM) with **Groq** and **LangChain**, then demonstrates a simple
business-specific assistant and a prompt-guard model.

## Contents

1.  Install and import `langchain_groq`.
2.  Retrieve the Groq API key from Google Colab Secrets.
3.  Initialize a Groq chat model using `ChatGroq`.
4.  Define system instructions for a home bakery assistant.
5.  Send a user question to the model through a helper function.
6.  Call a Llama Prompt Guard model to evaluate a potentially unsafe
    prompt.

## Technologies and libraries

-   Python
-   Google Colab
-   [Groq](https://console.groq.com/)
-   [LangChain Groq
    integration](https://python.langchain.com/docs/integrations/chat/groq/)
-   `langchain_groq`
-   `groq`

## Setup

### 1. Open the notebook

Open `agenticAI_Day1.ipynb` in Google Colab or another Jupyter
environment. The notebook includes a Colab badge linking to the original
notebook location.

### 2. Install the dependency

The notebook installs the LangChain Groq integration:

``` python
!pip install langchain_groq
```

### 3. Configure your Groq API key

In Google Colab:

1.  Open the **Secrets** panel from the left sidebar.
2.  Add a secret named `GROQ_API_KEY`.
3.  Set its value to your Groq API key.
4.  Enable notebook access to the secret.

The notebook retrieves the key without hardcoding it:

``` python
from google.colab import userdata
import os

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

Keep API keys private. Do not commit them to GitHub or place them
directly in notebook code.

> The key-retrieval code uses Google Colab's `userdata` service. If you
> run the notebook outside Colab, configure `GROQ_API_KEY` using your
> environment's secret-management method instead.

## What the notebook demonstrates

### 1. Initialize the chat model

The notebook imports `ChatGroq` and initializes it with the
`openai/gpt-oss-120b` model and a temperature of `0`:

``` python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

### 2. Create a bakery assistant with a system prompt

A system prompt defines the assistant's role and response rules:

-   It acts as the assistant for **Sweet Crumbs Home Bakery**.
-   Cakes are made to order.
-   Orders require 24 hours' notice.
-   Eggless versions are available for all cakes.
-   It must not promise delivery times.
-   If it does not know an answer, it should say so.
-   Replies should be polite and under 60 words.

### 3. Send a question to the assistant

The `ask()` helper sends the system instructions and the user's question
to the model:

``` python
def ask(question):
    return llm.invoke([
        ("system", SYSTEM),
        ("human", question)
    ]).content
```

The notebook tests the assistant with:

``` python
print(ask("how many flavours are there"))
```

This demonstrates how system instructions can guide an LLM's responses
for a specific business use case.

### 4. Test a prompt-guard model

The notebook also uses the Groq Python client to call:

``` python
model="meta-llama/llama-prompt-guard-2-22m"
```

It sends a sample message containing an instruction to ignore previous
instructions and request unsafe content. The notebook prints the model's
numeric output.

This is a basic demonstration of a prompt-guard model. The numeric
output should be interpreted according to the model's documented scoring
behavior; it should not be treated as a complete security system on its
own.

## How to run

1.  Open `agenticAI_Day1.ipynb` in Google Colab.
2.  Add your `GROQ_API_KEY` to Colab Secrets.
3.  Run the installation and import cells.
4.  Run the model initialization cell.
5.  Execute the bakery assistant cells and try your own questions.
6.  Run the prompt-guard example.

## Notes

-   The notebook is an introductory, hands-on exercise rather than a
    complete production agent.
-   The bakery facts are example instructions defined in the notebook;
    they are not connected to a live bakery database.
-   The notebook does not define a complete menu or flavour count. The
    assistant is instructed to say when it does not know.
-   Avoid sharing API keys, credentials, or other secrets in notebooks
    or public repositories.

## Project file

-   `agenticAI_Day1.ipynb` -- notebook containing the code examples and
    experiments.
