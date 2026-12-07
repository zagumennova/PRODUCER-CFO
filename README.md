# PRODUCER CFO — GitHub Pages demo

A self-contained, bilingual (RU/EN) production-finance demo. No build step, framework, API key, or server is required.

## Files
- `index.html` — complete interactive application.
- `README.md` — setup and usage instructions.

## Publish on GitHub Pages
1. Create a new GitHub repository (or open the repository you want to use).
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to finish deployment. The published URL will appear in the Pages settings.

## Features
- Five sections: Overview, Budget & Actuals, Cash Flow, Scenarios, Risks.
- Separate P&L revenue recognition from cash receipts and payments.
- Editable plan, actuals, estimate to complete (ETC), estimate at completion (EAC).
- Revenue streams: sponsorship, advertising integrations, distribution, partnerships.
- Contractual payment schedule linked to monthly cash flow.
- Scenario analysis for revenue, cost changes, and receipt delays.
- Risk register with probability, financial impact, and mitigation.
- CSV export and print-friendly report.
- RU/EN interface and responsive layout.

## Demo assumptions
All project names, counterparties, amounts, dates, and risks are fictional. The model is illustrative and is not statutory accounting, tax, investment, or production-budgeting advice. Amounts are entered in millions of the selected currency. The currency selector changes display formatting; it does not perform foreign-exchange conversion.

## Data storage
This demo currently runs as a standalone page. Changes are saved in the current browser's localStorage and restored on the same browser/device. Data is not synced between devices and is not sent to a server. For a production release, add user accounts, cloud backup, stronger validation, and automated calculation tests before using it with live client data.
