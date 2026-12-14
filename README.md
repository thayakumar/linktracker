# LinkScope

React + Vite on GitHub Pages with Apps Script and Google Sheets. [Configure owner login before rollout](apps-script/README.md). Old v4 deployments allow anonymous management until replaced. Public tracking remains at `/linktracker/?r=alias`. [Tracking privacy](public/privacy.html).

Node 24 · `npm ci` · `npm test` · `npm run build`. Pushes to main publish via Actions. VITE_GOOGLE_SCRIPT_URL optionally selects the existing public /exec endpoint. Use an isolated test deployment for development. The legacy standalone Node service is separate.
