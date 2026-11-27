# Auto Business Actions

A self-hostable, DeepSeek-powered multi-business operating dashboard. Open source project demo, not a hosted commercial SaaS.

## Try the dashboard
Enable GitHub Pages in Settings → Pages → Deploy from a branch → main / (root).
The demo address will be https://tbenitz.github.io/Auto-Business-Actions/ once Pages finishes deployment.
You can also download index.html and serve it with a local HTTP server. Use Connections to enter a DeepSeek API key, create a business and run an individual agent or the launch pipeline. Browser access to DeepSeek may depend on its CORS configuration; use the private server if blocked.

## What works in the implementation
- Multi-business portfolio with country, language, customer, budget, brand, goals and shared knowledge.
- Ten AI specialists: strategy, product creation, QA improvement, SEO, social, customer discovery, outreach, ads, finance and operations.
- Real DeepSeek chat completions; optional built-in web tools on research tasks using deepseek-flash. Source suggestions and model-reported claims still require verification.
- Sequential launch pipeline and retained deliverables, sandboxed HTML product preview, HTML/text export, approval/rejection, activity log, backup/import, workspace branding.
- Per-business recurring draft-generation cycles. Browser cycles require an open tab. Private server cycles work with the browser closed.
- Optional explicitly approved HTTPS webhook dispatch to a service you control; this is not direct social/Stripe/email/ad integration. Webhook acceptance is not proof of downstream execution.

## Private server (Python 3.10+, no third-party packages)

Clone this repository or download the files together. On Linux/macOS:

    export DEEPSEEK_API_KEY="your-key"
    python3 server.py

On Windows PowerShell:

    $env:DEEPSEEK_API_KEY="your-key"
    python server.py

Open http://127.0.0.1:8765. Create or import a workspace, then enable Autopilot and pick agents and interval. The server must stay running and have internet access for DeepSeek. A remote private machine can run it while your personal computer is off. Keep business information and API keys private; never commit exported workspace files.

Server environment variables:
- DEEPSEEK_API_KEY: required for AI.
- ABA_DATA: private state file path (default private-workspace.json); use a persistent volume for hosting.
- ABA_HOST: default 127.0.0.1. For non-loopback binding set ABA_PASSWORD, use username admin and put the server behind HTTPS and an access-controlled reverse proxy. Do not expose directly to the public internet.
- ABA_PORT: default 8765.
- ABA_APPROVED_WEBHOOK: optional HTTPS webhook URL for approved deliverables. Configure downstream validation, permissions, idempotency, spend limits and confirmation. Never connect to unrestricted bulk send/spend endpoints. The webhook receives the approved deliverable and business ID/name; it may contain sensitive information. The dashboard requires an explicit dispatch confirmation.
- ABA_PASSWORD: optional local HTTP Basic password, mandatory when binding externally.

The server stores private JSON atomically and uses revision checks to prevent background jobs overwriting newer changes. If a save conflict appears, export unsaved work before reloading. The browser demo stores workspace data locally and its API key in session storage. Treat generated HTML as untrusted: the built-in preview restricts it; inspect downloaded code before hosting. No generated app is automatically published.

## External integrations / roadmap
The product generator creates browser applications/static sites, not full backend provisioning. Finance can suggest pricing and use an existing Stripe Payment Link supplied by the owner; actual Stripe checkout creation, subscriptions, databases, hosting and domain setup are not provisioned. Marketing agents generate content, contact research and drafts. They do not natively publish posts, send emails, warm inboxes, run paid ads or track conversion analytics. Connect a reviewed external workflow via the optional webhook or implement provider-specific adapters. Follow provider terms, applicable privacy/marketing law and opt-out requirements.

GitHub Pages is for the project demo; host a real commercial business or production SaaS on an appropriate hosting service. DeepSeek token usage and third-party hosting or services may incur fees. There is no promise of unlimited free use or guaranteed business outcomes.

## Verification
The browser script has been syntax-checked. Live API requests, provider connections and production deployment require credentials/configuration and have not been end-to-end validated.

## v1.2 — Plan-first onboarding

Enter just a business idea; name and all other profile fields are optional. With DeepSeek connected, creating a business automatically generates a strategy plan and opens Deliverables. Existing businesses can use **Generate business plan** on Overview. The strategy response must contain ten distinct substantive sections, including pricing, customer acquisition, operations, a 30/60/90-day roadmap and first-week tasks. Incomplete outputs are retried automatically; if live research fails, the fallback must label assumptions and unverified hypotheses. Existing profiles and deliverables are preserved. Browser validator smoke tests cover rejected questionnaires, profile echoes and duplicated sections; live model output requires an API key to verify.
