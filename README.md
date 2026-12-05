# **EXP 3 – ADVANCED PROMPT ENGINEERING TECHNIQUES**
# Date: 05-12-2026
# Reg Number: 212225040132

## **1. AIM**

To understand and implement advanced prompt engineering techniques using an AI-powered customer support chatbot.

## **2. OBJECTIVE**

1. To understand different advanced prompt engineering techniques.
2. To design prompts for a customer support chatbot.
3. To generate responses using different prompting techniques.
4. To compare the outputs of different AI tools.
5. To evaluate the accuracy, clarity, and usefulness of chatbot responses.

## **3. INTRODUCTION**

Prompt engineering is the process of writing instructions to guide an AI model to produce the required output.

In this experiment, an AI-powered chatbot is designed to help customers with:

- Product troubleshooting.
- Order tracking.
- General customer inquiries.
- Product information.
- Customer complaints.

Four prompting techniques are used:

1. Straightforward Prompting
2. Tabular Format Prompting
3. Missing Word Prompting
4. Preceding Question Prompting

These techniques help generate accurate, organized, and user-friendly chatbot responses.

## **4. EXPLANATION OF PROMPT ENGINEERING TYPES**

### **4.1 Straightforward Prompting**

**Definition:**

Straightforward prompting means giving a direct and simple instruction to an AI without unnecessary details.

**Example:**

"Explain how to troubleshoot a mobile phone that is not charging."

**Chatbot Prompt:**

```
You are a customer support chatbot.
Help customers solve product-related problems.
If a customer says their mobile phone is not charging,
provide simple troubleshooting steps.
Use polite and easy English.
```

**Sample AI Output:**

Hello! I'm happy to help you.

If your mobile phone is not charging, follow these steps:

1. Check whether the charging cable is properly connected.
2. Try another compatible charging cable.
3. Restart your mobile phone.
4. Check whether the charging port is clean and undamaged.
5. If the problem continues, contact customer support.

Thank you for contacting us!

**Observation:**

The AI provides a direct, simple, and understandable answer. This technique is useful for basic customer questions.

### **4.2 Tabular Format Prompting**

**Definition:**

Tabular Format Prompting means asking AI to present information in a table with rows and columns. It makes information easy to read, compare, and understand.

**Example:**

"Compare laptops and desktop computers in a table."

**Chatbot Prompt:**

```
You are a customer support chatbot.
Provide customer support information in tabular format.

Create a table with the following columns:
Customer Problem, Possible Reason, Solution.

Include these problems:
1. Product not working.
2. Order not delivered.
3. Payment failure.
4. Product damaged.
5. Login problem.

Use simple English.
```

**Sample AI Output:**

| Customer Problem    | Possible Reason       | Solution                                |
| ------------------- | --------------------- | --------------------------------------- |
| Product not working | Technical issue       | Restart the product                     |
| Order not delivered | Delivery delay        | Check tracking status                   |
| Payment failure     | Bank or network issue | Try again after checking payment status |
| Product damaged     | Handling problem      | Contact customer support                |
| Login problem       | Incorrect password    | Reset the password                      |

**Observation:**

The AI organizes information in a clear table. This technique is useful when customers have multiple questions or problems.

### **4.3 Missing Word Prompting**

**Definition:**

Missing Word Prompting means providing an incomplete sentence with a blank space and asking AI to fill in the missing information.

**Example:**

"The capital of India is \_\_\_\_\_\_."

**Answer:** New Delhi.

**Chatbot Prompt:**

```
You are a customer support chatbot.

Complete the following sentences with suitable answers.

1. To track an order, customers need an ______ number.
2. To reset a password, customers should select the ______ option.
3. For product replacement, customers should contact ______.
4. A product warranty provides protection against certain ______.

Fill in the blanks using simple and correct answers.
```

**Sample AI Output:**

1. To track an order, customers need an **order** number.
2. To reset a password, customers should select the **Forgot Password** option.
3. For product replacement, customers should contact **customer support**.
4. A product warranty provides protection against certain **manufacturing defects**.

**Observation:**

The AI correctly completes the missing words and provides suitable answers. This technique is useful for checking customer knowledge and answering simple questions.

### **4.4 Preceding Question Prompting**

**Definition:**

Preceding Question Prompting means asking a related question before the main question. This helps AI understand the context and generate a more relevant answer.

**Example:**

Question 1: What is online shopping?

Question 2: How can customers track their online orders?

**Chatbot Prompt:**

```
You are a customer support chatbot.

First, understand the customer's situation by considering
these questions:

1. Did the customer successfully place an order?
2. Does the customer have an order ID?
3. Has the estimated delivery date passed?

Based on these questions, answer the main query:

"My order has not arrived. What should I do?"

Provide a polite and helpful response in simple English.
Do not invent tracking information.
```

**Sample AI Output:**

Hello! Sorry for the inconvenience.

I can help you check your order.

First, please confirm whether your order was successfully placed. If yes, please provide your order ID.

You can follow these steps:

1. Open the shopping application.
2. Go to My Orders.
3. Select your order.
4. Check the latest delivery status.

If the estimated delivery date has passed, please contact our customer support team for further assistance.

Thank you for your patience!

**Observation:**

The AI understands the customer's situation before providing a solution. This technique is useful for handling complex customer queries.

## **5. AI-POWERED CUSTOMER SUPPORT CHATBOT – WORKING PROCESS**

The chatbot helps customers solve their problems through AI-generated responses.

**Working Flowchart:**

<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/f6b95415-6224-40ab-8411-12e453cdc0c5" />

**Steps:**

1. Customer enters a question.
2. Chatbot receives the query.
3. AI identifies the type of problem.
4. Prompt engineering technique is applied.
5. AI generates a suitable response.
6. Customer receives the solution.
7. If the issue is not solved, the chatbot directs the customer to human support.

## **6. COMPARISON OF AI TOOLS**

The four prompting techniques can be tested using different AI platforms:

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Microsoft Copilot

**Comparison of sample outputs:**

| Prompt Type        | ChatGPT                | Gemini            | Claude AI                | Copilot            |
| ------------------ | ---------------------- | ----------------- | ------------------------ | ------------------ |
| Straightforward    | Direct solution        | Simple answer     | Detailed explanation     | Short answer       |
| Tabular Format     | Organized table        | Clear table       | Detailed table           | Structured table   |
| Missing Word       | Correct completion     | Quick completion  | Context-based completion | Direct completion  |
| Preceding Question | Context-based response | Relevant response | Detailed response        | Practical response |

**Note:** These are illustrative output characteristics for the practical record. They are not verified results from live testing of all four AI platforms.

## **7. EVALUATION CRITERIA**

The chatbot outputs are evaluated using the following criteria.

| Criteria      | Description                     | Marks   |
| ------------- | ------------------------------- | ------- |
| Accuracy      | Provides correct answers        | 20      |
| Clarity       | Easy to understand              | 20      |
| Relevance     | Answers the customer's question | 20      |
| Completeness  | Provides sufficient information | 15      |
| User-Friendly | Polite and helpful response     | 15      |
| Formatting    | Proper presentation of answers  | 10      |
| **Total**     |                                 | **100** |

## **8. SAMPLE PERFORMANCE EVALUATION**

The following table shows hypothetical scores to demonstrate the evaluation process.

| AI Tool           | Straightforward | Tabular | Missing Word | Preceding Question |
| ----------------- | --------------- | ------- | ------------ | ------------------ |
| ChatGPT           | 90              | 94      | 91           | 95                 |
| Gemini            | 88              | 92      | 89           | 93                 |
| Claude AI         | 92              | 95      | 93           | 94                 |
| Microsoft Copilot | 87              | 90      | 88           | 91                 |

Note: These scores are sample values, not actual experimental measurements. Replace them with scores obtained from your own testing if required.

## **9. COMPARISON AND ANALYSIS**

Based on the sample outputs:

1. **Straightforward Prompting:** Best for simple customer questions and quick answers.
2. **Tabular Format Prompting:** Best for organizing customer problems and their solutions.
3. **Missing Word Prompting:** Best for completing incomplete information and answering basic questions.
4. **Preceding Question Prompting:** Best for understanding customer situations before providing solutions.

**AI Tool Analysis:**

- ChatGPT provides clear and organized customer support responses.
- Gemini provides simple and quick answers.
- Claude AI provides detailed and well-structured explanations.
- Microsoft Copilot provides direct and practical solutions.

## **12. RESULT**

The four advanced prompt engineering techniques were studied and implemented for an AI-powered customer support chatbot.

Straightforward Prompting generated direct answers, Tabular Format Prompting organized information clearly, Missing Word Prompting completed incomplete sentences, and Preceding Question Prompting generated context-based responses.

The outputs were compared using different AI tools and evaluated based on accuracy, clarity, relevance, completeness, user-friendliness, and formatting.



