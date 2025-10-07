# Google Sheets CRM Automation

A smart CRM built entirely inside Google Sheets with Google Apps Script.

## Features
- Auto-send “Deal Closed” emails when a project is marked as won.
- Sends reminder emails every 7 days after last interaction.
- Logs every email sent with date, project ID, and message type.
- Automatically updates status and last contact fields in the CRM.

## Tech Used
- Google Sheets
- Google Apps Script (MailApp)
- Triggers for daily automation

## How to Use
1. Open a new Google Sheet.
2. Go to **Extensions → Apps Script**.
3. Paste the code from `crm-email-automation.gs`.
4. Set a daily trigger in **Triggers → Add Trigger**.
5. Update email templates and sheet names as needed.

## Author
Built by [Thiyagesh R] — CRM Automation Developer.
