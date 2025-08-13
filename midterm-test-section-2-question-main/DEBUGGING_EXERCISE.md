# LangChain Debugging Exercise - Exam

## Objective
Demonstrate your debugging skills by identifying and fixing bugs in a LangChain application using the help of LLM.

## Setup
1. Ensure you have your Google API key set in `.env`
2. Install dependencies: `uv sync` or `pip install -r requirements.txt`

## Your Task
This LangChain application contains **5 intentional bugs**. Your job is to:

1. **Find each bug** by running and testing the application
2. **Use an LLM** to help with debugging
3. **Fix each bug** and verify the solution works
4. **Document your debugging process**

## Getting Started
Run the application to begin identifying issues:
```bash
uv run demo.py
# or
uv run main.py
```

Test different functionalities to discover all bugs.

## Documentation Required

For each bug you find and fix, write in a file call `DEBUGGING_FINDINGS.md` that has the following details:

```markdown
## Bug #X: [Brief Description]

**Error/Issue Observed:**
[Describe what went wrong]

**LLM Assistance Used:**
[Summarize how you used the LLM to help debug]

**Root Cause:**
[What was actually wrong]

**Fix Applied:**
[Show the code changes you made]


**Verification:**
[How you confirmed the fix worked]
```

## Bug #1: [Brief Description]

**Error/Issue Observed:**
run_demo fails to run

**LLM Assistance Used:**
This message appears: "No Google API key found. Using mock responses for demo."

**Root Cause:**
Your .env file contains the GOOGLE_API_KEY environment variable, but it is not loaded in demo.py. You need to call load_dotenv() to load the .env file.

**Fix Applied:**
def run_demo():
"""Run a demonstration of the application features."""
print("🚀 LangChain Application Demo")
print("=" * 40)


load_dotenv()


## Bug #2: [Brief Description]

**Error/Issue Observed:**
[Describe what went wrong]
ai did not respond to the user's question
**LLM Assistance Used:**
Ask the LMM what went wrong.

**Root Cause:**
The prompt template in your router.py file contains the placeholder "This is a correct prompt and it is correct." This causes the model to analyze the sentence itself instead of generating useful responses or parameters based on user input.

**Fix Applied:**
template="""This is a correct prompt and it is correct."""

template="""
Given the user query and the tool description, extract the relevant parameter(s) from the query that should be passed to the tool.

Tool description: {tool_description}
User query: {query}

Extracted parameter(s):
"""

template="""
You are a helpful assistant. Given the following conversation context and the latest user message, provide an appropriate response.

Conversation context:
{context}

User message:
{message}

Assistant response:
"""
template="""This is a correct prompt and it is correct."""
**verify**:


**Verification:**
--- Demo 1 ---
Query: What's the weather like in Tokyo?
Response: I cannot provide real-time weather updates. My knowledge is based on the data I was trained on, which doesn't include live information.

To get the current weather in Tokyo, I recommend checking a reliable weather website or app, or using a search engine like Google.

--- Demo 2 ---
Query: Calculate 5 * 3
Response: 5 multiplied by 3 is 15.
```


# Check if API key is available
if not os.getenv("GOOGLE_API_KEY"):
print("⚠️  No Google API key found. Using mock responses for demo.")
run_mock_demo()
return

# Initialize LLM
llm = ChatGoogleGenerativeAI(
model="gemini-2.5-flash",
temperature=0.7,
google_api_key=os.getenv("GOOGLE_API_KEY")
)


**Verification:**
=The "No Google API key found. Using mock responses for demo." message no longer appears.
```

## Bug #3: [Brief Description]

**Observed Errors/Issues:**
(.venv) @wuyiao172 ➜ /workspaces/py (main) $ /workspaces/py/.venv/bin/python /workspaces/py/midterm-test-section-2-question-main/demo.py
🚀 LangChain Application Demo
==========================================
Traceback (most recent call last):
File "/workspaces/py/midterm-test-section-2-question-main/demo.py", line 59, in <module>
run_demo()
File "/workspaces/py/midterm-test-section-2-question-main/demo.py", line 37, in run_demo
router = ConversationRouter(llm)
^^^^^^^^^^^^^^^^^^^^^^^^
TypeError: ConversationRouter.__init__() missing 1 required positional argument: 'tools'

**LLM assistance used:**
Send this issue to him

**Root cause:**
You are missing the tools argument when initializing ConversationRouter. You need to pass tools as the second argument to ConversationRouter.

**Fix applied:**
router = ConversationRouter(llm, tools)

**Verification:**
Change to
router = ConversationRouter(llm, tools)




## Success Criteria

Your submission is complete when:
- [ ] All bugs are identified and fixed
- [ ] The application runs without errors
- [ ] All features work as expected
- [ ] Documentation (DEBUGGING_FINDINGS.md) is provided for each bug
- [ ] You can demonstrate the working application

## Submission
Submit your solution to Github. Attach the github link to the exam form.

## Notes
- You may use any LLM tool to assist with debugging
- Focus on understanding the root cause, not just applying fixes
- Test thoroughly to ensure your fixes don't introduce new issues