# AI-Customer-Support-Bot

🎯 Project Objective
This project simulates an intelligent AI customer support agent for Adidas. It leverages Large Language Models (LLMs) and external databases to handle real-time product inquiries, order tracking, and automated support ticket escalation.

🚀 Features
Natural Language FAQ: Answers questions about products and shipping using context-aware responses.

Order Tracking: Connects to a live database to provide real-time status updates using Order IDs.

Session Memory: Retains conversation context (e.g., user name and previous issues).

Escalation Logic: Automatically creates a support ticket in the database if the AI cannot resolve an issue or upon user request.

WhatsApp Integration: Functions as a live chat interface via Twilio.

🛠️ Technical Stack
Automation Engine (Backend): n8n (Workflow Automation)

LLM Provider: Groq (Running GPT-4o / Llama 3)

Database: AirTable (For Inventory, Orders, and Tickets)

Interface: WhatsApp (via Twilio API)

📂 Project Structure
Workflow.json: The exported n8n workflow containing the logic.

Inventory.csv: Dataset containing product names, prices, and details.

Orders.csv: Mock database of customer orders and tracking statuses.

Tickets.csv: Escalation log where the bot records support tickets.

README.md: Project documentation.

📝 LLM Prompting & Logic
The bot (named "Alex") is guided by a System Prompt that defines its persona and constraints:

System Persona: "You are Alex, the AI WhatsApp Assistant for Adidas. Your goal is to provide fast, friendly, and accurate support. You have access to tools to check inventory and order status."

Escalation Logic: "If a user reports a complex issue like a damaged item or explicitly asks for a human, use the Create Ticket tool to log their details into the system."

⚙️ Setup Instructions
Database: Import the provided .csv files into three separate tables in AirTable.

Workflow: Import the Workflow.json into your n8n instance.

API Keys: Configure the following environment variables/credentials in n8n:

GROQ_API_KEY: For LLM response generation.

TWILIO_AUTH: For WhatsApp messaging.

AIRTABLE_PAT: For database read/write access.

Webhooks: Copy the n8n production webhook URL and paste it into the Twilio Sandbox settings.

🎥 Demo
[Link to your Demo Video or Google Drive]

✅ Checklist Fulfillment
[x] Contextual memory implemented.

[x] Database session tracking via AirTable.

[x] Escalation scenario simulated.

[x] README documenting prompts.
