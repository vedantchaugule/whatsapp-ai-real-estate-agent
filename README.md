# WhatsApp AI Real Estate Agent

An AI sales assistant for real estate businesses that chats with property buyers on WhatsApp, built in **n8n**. It understands what the customer wants, answers questions from your FAQ sheet, books site visits and keeps following up with leads automatically.

## ✨ What it does
- **Qualifies buyers:** asks for name, city/locality, budget, property type (1BHK, 2BHK, plot, commercial…) and timeline, one or two questions at a time
- **Answers questions** about prices, locations, RERA, loans, amenities, possession and documents, using only your FAQ sheet
- **Scores leads** as Hot, Warm or Cold and saves everything to a Google Sheet (matched by mobile number)
- **Books site visits** on Google Calendar once the customer confirms a date and time
- **Sends emails:** a confirmation to the customer and a full lead summary to the sales team
- **Follow-up engine (work in progress):** every day at 10 AM it picks leads that are due for a follow-up, writes a personalised follow-up message and plans the next one (after 1, 3 and 7 days, max 5 times). Leads that said "not interested" are skipped. Sending these on WhatsApp is the next step I'm adding.
- Talks in **English, Hindi or Hinglish**, matching the customer

## 🔄 How it works
```
Chat flow
  WhatsApp message → Prepare fields (message, name, number, date/time)
    → AI Agent (Gemini + memory + Think)
        tools: FAQ sheet · Save lead · Google Calendar · Gmail (client) · Gmail (team)
    → Reply on WhatsApp

Follow-up flow
  Daily 10 AM → Read Lead Sheet → Filter leads due for follow-up
    → Loop: build follow-up message → update the lead row  (WhatsApp send: coming next)
```

## 🧰 Built with
n8n · Google Gemini · WhatsApp Cloud API · Google Sheets · Google Calendar · Gmail

## 📊 Google Sheet tabs
- **Realestate FAQ:** your approved answers (prices, projects, loans, documents…)
- **Lead Sheet:** Lead ID, Date, Name, Mobile Number, Email id, City, Customer Type, Requirement, Lead Status, Conversation Summary, Site Visit, Next Follow-up At, Follow-up Count, Last Follow-up Sent At, Stop Follow-up

## 🚀 Setup
1. In n8n, go to **Workflows → Import from File** and pick `workflow.json`.
2. Add your credentials: WhatsApp Cloud API, Google Sheets, Google Calendar, Gmail and Google Gemini.
3. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_WHATSAPP_PHONE_NUMBER_ID` and `your-email@example.com` (team email and calendar).
4. In the **AI Agent** system prompt, replace `[COMPANY NAME]` and `[CITY/AREA]`.
5. Fill in the FAQ tab, then activate the workflow.

> All API keys, phone numbers, emails and sheet IDs have been removed from this public version.

---
Built by [Vedant Chaugule](https://github.com/vedantchaugule) · [receptly-ai.netlify.app](https://receptly-ai.netlify.app)
