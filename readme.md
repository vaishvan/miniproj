 Optimizing LLM Stepwise Problem Solving with DSPy
Overview
This Colab notebook demonstrates how to optimize a Large Language Model (LLM) using DSPy to solve difficult quantitative problems, such as JEE Advanced physics and math questions, with step-by-step reasoning while minimizing the number of model calls (prompts).
We aim to achieve:
Accurate reasoning: The LLM produces correct, chain-of-thought solutions.


Efficiency: Fewer prompts are required to reach correct solutions.


Reproducibility: Deterministic outputs with configurable temperature.


Quantitative problem coverage: Physics, mechanics, optics, EM, and modern physics.



 Setup Instructions
`Open the notebook in Colab.`


Install required packages:


`!pip install dspy-ai`

Set your OpenAI API key:


```import os
os.environ["OPENAI_API_KEY"] = "your_openai_api_key_here"  # Or ensure OPEN_AI_KEY is set```

Import and configure DSPy:


from dspy import compile_module, Example
import openai

# Configure LLM for DSPy
llm_config = {
    "model": "gpt-4o",
    "temperature": 0.0,  # deterministic stepwise reasoning
}

# Initialize and compile your DSPy module
compiled_module = compile_module(
    examples=[],  # can be filled with Example(...) objects for few-shot learning
    llm_config=llm_config
)


Objective
The notebook is designed to test and fine-tune an LLM to handle complex quantitative reasoning tasks by:
Feeding the LLM previous-year JEE Advanced questions.


Encouraging Chain-of-Thought (CoT) reasoning.


Minimizing the number of prompts required to arrive at a correct answer (optimized via DSPy).


Comparing the predicted answer against expected solutions to evaluate correctness and efficiency.



 How DSPy Optimization Works
DSPy (Decision Space Python) allows you to:
Compile problem-solving modules that wrap your LLM calls.


Define Examples to guide the LLM with few-shot reasoning.


Track and optimize prompts: DSPy monitors how many LLM calls are needed to reach the final answer.


Adjust hyperparameters like temperature and call_penalty to balance creativity vs. determinism.


Key steps:
Feed a question to the compiled DSPy module.


DSPy evaluates multiple reasoning paths internally.


The optimizer selects the shortest reasoning chain that reaches the correct answer.


The module outputs:


Chain-of-Thought reasoning


Final answer


LM call statistics


This approach is particularly effective for difficult multi-step problems, such as JEE Advanced questions, where naive prompting may require repeated back-and-forth.

 Questions Included
This notebook includes five quantitative JEE Advanced problems for testing:
Physics — Strings / Musical Instrument (JEE Advanced 2019)


Objective: Match strings to frequencies with detailed step-by-step reasoning.


Mechanics / Kinematics (JEE Advanced 2021)


Objective: Compute time of rest and total distance traveled for a particle.


Electrostatics / Electric Field (JEE Advanced 2020)


Objective: Locate the point where the net electric field is zero.


Optics / Thin Lens (JEE Advanced 2019)


Objective: Find image distance and magnification using the lens formula.


Modern Physics / Radioactivity (JEE Advanced 2018)


Objective: Compute remaining mass and activity after a given time.


Each question is configured to produce stepwise reasoning and a numeric or categorical final answer.

 How to Run the Notebook
Run the setup cell to install DSPy and configure the LLM.


Run each question cell sequentially:


The module will output chain-of-thought reasoning.


The module will print LM calls used to solve the problem.


Extracted final answer is displayed (if numeric).


Optionally, adjust temperature and call_penalty to see effects on reasoning efficiency.



 Expected Output
For each question, the notebook prints:
The original question


The model’s stepwise reasoning


Final answer (numeric or categorical)


Number of LLM calls


Example:
Time at rest: 6 s
Total distance: 54 m
LM calls: 1

This lets you measure both accuracy and prompt efficiency.

💡 Notes & Best Practices
Temperature = 0 ensures deterministic stepwise reasoning.


Use few-shot Examples to improve model accuracy for JEE-type quantitative questions.


call_penalty can be tuned in DSPy to minimize prompt usage.


This setup can be adapted to Math, Physics, Chemistry, or any multi-step reasoning domain.



🔗 References
DSPy Documentation: https://dspy.ai


OpenAI API: https://platform.openai.com


JEE Advanced Previous Year Papers: Official JEE Advanced archives.



End of README

