# invoice-

InvoiceCraft is a web app for designing and sending invoices, receipts, quotations and emails from a template library. The React front end (`src/App.tsx`, about 27 KB) offers template galleries for all four document types, a live customisation panel, payment records and user preferences, and renders documents for high-quality PDF output; a small Vercel API (`api/`) sends the finished documents by email. It is built with React 19, Vite and Tailwind CSS, and needs email-service credentials configured to send anything.
