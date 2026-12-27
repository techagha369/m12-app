# m12-app — MR. TWELVE (M12) Demo

Demo recreation of the M12 home-appliances shop app (original: https://codeaibc.commandercity.org/agha369/m12/), rebuilt for GitHub Pages.

**Live demo:** https://techagha369.github.io/m12-app/

## Important: sample data only
All names, contact numbers, ID numbers and amounts in this repo are fictional sample data. No real customer or shop data was copied. Do not enter real data into the public demo.

## What is included
- `index.html` — the whole app in one file (HTML + CSS + JavaScript, no build step)
- Dashboard with sample sales, outstanding balance, profit and inventory cards
- Sections matching the original menu: Home, + Collection, + Sale, Cases (searchable register), + Kharcha, Inventory, Stock +/-, Ledger, Purchasing, + Purchase, Daily Closing, Monthly Profit, Balance Sheet, + Customer, + Product, Opening Balance
- Demo forms save entries only in the visitor's own browser (localStorage); Reset demo entries clears them

## Limitations
- The original app's source code could not be downloaded/exported from CodeAIBC through the browser, so this is a look-alike recreation based on the visible screens, not the original code.
- Login gate is demo-only (admin/admin = full access, user/user = staff-limited, hiding delete/expenses/reports); there is no backend, database or multi-user sync. Add/edit entries update dashboard, cases, inventory, ledger and report totals live from localStorage. Data does not persist across devices and is not shared between visitors.
- Calculations are simplified sample figures for demonstration; verify against the original app before any real accounting use.

## Run locally
Open `index.html` in any browser, or serve the folder with any static file server.
