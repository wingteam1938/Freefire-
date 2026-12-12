# Free Fire ID Store — GitHub / Vercel Demo

A mobile-first visual prototype inspired by the supplied reference videos.

## Run locally
Open `index.html` in a browser, or use VS Code Live Server.

## Publish on GitHub
1. Create a GitHub account and a new **public** repository, for example `ff-id-store`.
2. Upload `index.html`, `style.css`, `app.js`, and this README to the repository root.
3. Commit the files.
4. For a static preview, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/root`, then Save.

## Publish on Vercel
1. Sign in to Vercel using GitHub.
2. Choose **Add New → Project** and import the repository.
3. Framework preset: **Other**. Build command: leave empty. Output directory: `.`.
4. Deploy. Vercel will provide a demo URL.

## Demo admin
Open the site → tap **ADMIN** → password `demo123`.

## Important limitations — demo only
This is a frontend-only prototype. Data is saved in the current browser's `localStorage`; it is not shared with other devices and may be cleared by the browser. The demo admin password is visible in `app.js` and is NOT secure. Do not collect real customer data or accept real payments with this demo.

The QR is a UPI payment intent generated from the UPI ID and account amount entered in demo admin settings. A QR code or UPI app redirect does not verify a payment. Production requires:
- Server-side authentication, authorization and admin roles.
- Database-backed listings, orders and audit logs.
- Server-side validation and safe image storage.
- Payment gateway/webhook verification or careful manual UTR reconciliation.
- Rate limiting, CSRF protection, secure sessions, HTTPS and backups.
- A clear account-transfer/refund policy and compliance with applicable game/platform terms.

A static GitHub Pages deployment cannot run a secure backend. Vercel can host server functions, but this prototype does not include them. For the later Hostinger PHP/MySQL migration, the backend and database must be built separately.
