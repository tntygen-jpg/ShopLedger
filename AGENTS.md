# ShopLedger contributor notes

## Stack
- Node.js with CommonJS modules and Express 4; `body-parser` parses JSON requests.
- Browser interface is static HTML, CSS, and JavaScript served from `public/`.
- Application records are stored in `data/db.json` through `lib/store.js`.

## Module map
- `routes/customers.js` — customer listing and Khata settlement endpoints.
- `routes/orders.js` — order listing, lookup, placement, and cancellation endpoints.
- `routes/products.js` — product listing and active coupon endpoint.
- `routes/reports.js` — dashboard, GST reconciliation, pricing preview, and admin export endpoints.
- `lib/coupons.js` — coupon normalization, lookup, validation, discount calculation, and active coupon listing.
- `lib/dates.js` — date formatting, date-key normalization, and fiscal-year lookup.
- `lib/inventory.js` — product lookup, sellable stock, stock checks, reserve/release, and inventory summary.
- `lib/invoice.js` — computes invoice figures and renders printable HTML invoices.
- `lib/ledger.js` — customer balances, Khata order debits/reversals, and settlement records.
- `lib/orders.js` — adds, retrieves, cancels, and filters orders.
- `lib/pricing.js` — subtotal, coupon discount, and checkout total calculations.
- `lib/reports.js` — dashboard summary and invoice-to-order GST reconciliation.
- `lib/store.js` — reads/writes the JSON data file and appends audit entries.
- `lib/tax.js` — resolves GST rates and splits totals into CGST and SGST.

## Commands
- Start the app: `node server.js` (the package also defines `npm start`).
- Run tests: `node --test` (the package's current `npm test` script is a placeholder that exits with failure).

## Rules
1. Write characterization tests before changing behaviour.
2. Change only the module(s) the ticket is about.
3. Tests never read or write `data/db.json`; they use in-memory data.
4. Add no dependencies.
5. Make the smallest fix that works.

## Current ticket
Invoice total and GST breakdown do not match what the customer was billed. Allowed files: `lib/invoice.js` (`lib/tax.js` only if truly needed).

