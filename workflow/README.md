# Workflow file

`Psych_NP_Intake_MVP_v3.json` is the final n8n workflow export (50 nodes). **Synthetic data only. Not for clinical use.** It contains no credentials or API keys; every name, phone number and email address in it is fictional (`example.com`, `555` numbers).

v3 includes the two fixes found in testing: the AI step retries once and routes any error to a fallback that still sends the NP a yellow "AI UNAVAILABLE" review task, and the AI crisis-flag branch runs the urgent alert and the NP review task in parallel. It also includes the decline-and-re-offer loop (up to 3 offers, then an NP call task) and a test-input node with the synthetic test cases.

## Import (about 10 minutes)

1. In n8n, choose **Workflows → Import from file** and pick the JSON.
2. Replace every `practice.calendar@example.com` with a test Google Calendar ID (use a test account, not a personal or clinic calendar).
3. Add your own **Anthropic** credential to the "AI model (Claude)" node and a **Google Calendar** credential to each Calendar node.
4. **Publish (activate)** the workflow. The Calendar trigger that handles invite responses only polls while the workflow is active.
5. Either open the form URL on the "1 · Intake form" node and submit a fictional patient, or open **Sample input (pick case)**, set `CASE` (for example `TC-01`), and run **▶ Test run**.

## What to expect

- A routine case creates a blue **Intake review** task on the calendar with a summary, acuity, quoted risk flags, a draft reply and three one-click links.
- A "Yes" to the safety question, or crisis language, creates a red **URGENT** alert before any AI call.
- An out-of-state, Medicare or out-of-network case creates an **Exception review** task (Gate A).
- Clicking **Accept and book** turns the task green and sends a 20-minute intake invite to the form's email address.

Do not enter real patient information. A real deployment requires a signed Business Associate Agreement with every vendor that touches patient data.
