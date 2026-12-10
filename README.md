<p align="center">
  <a href="https://julianyankah.com"><img src="./assets/banner-v2.svg" alt="Hey, I'm Julian Yankah. Software engineer based in Atlanta. Production systems and applied AI." width="100%"></a>
</p>

<p align="center">
  <a href="https://julianyankah.com"><img alt="Portfolio" src="https://img.shields.io/badge/PORTFOLIO-julianyankah.com-c8ff00?style=flat-square&labelColor=0b0b0b"></a>
  <a href="https://www.linkedin.com/in/julian-yankah-498719235/"><img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-julian--yankah-c8ff00?style=flat-square&labelColor=0b0b0b"></a>
  <a href="https://julianyankah.com/Julian_Yankah_Resume.pdf"><img alt="Résumé" src="https://img.shields.io/badge/R%C3%89SUM%C3%89-PDF-c8ff00?style=flat-square&labelColor=0b0b0b"></a>
  <a href="mailto:yankahjulian@gmail.com"><img alt="Email" src="https://img.shields.io/badge/EMAIL-yankahjulian%40gmail.com-c8ff00?style=flat-square&labelColor=0b0b0b"></a>
</p>

### `01 /` About

I'm a Ghanaian-American software engineer from Mableton, Georgia. By day I'm a **Programmer Analyst at Associated Credit Union**, building software inside the core banking platform, including an in-house AI system that flags suspicious account activity before it escalates. On my own time I run **Simpl-E**, where I ship real products for real clients.

I like software that holds up past the demo.

> **Latest build:** [IRROPS Assistant](https://github.com/yankah-julian/irrops-assistant), an agent on Amazon Bedrock AgentCore with Guardrails, retrieval, MCP, and evaluations that prove it works.

### `02 /` Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-0b0b0b?style=flat-square&logo=python&logoColor=c8ff00">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b0b0b?style=flat-square&logo=typescript&logoColor=c8ff00">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0b0b0b?style=flat-square&logo=javascript&logoColor=c8ff00">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-0b0b0b?style=flat-square&logo=postgresql&logoColor=c8ff00">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native_(Expo)-0b0b0b?style=flat-square&logo=expo&logoColor=c8ff00">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-0b0b0b?style=flat-square&logo=nextdotjs&logoColor=c8ff00">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0b0b0b?style=flat-square&logo=nodedotjs&logoColor=c8ff00">
  <img alt="Amazon Bedrock" src="https://img.shields.io/badge/Amazon_Bedrock-0b0b0b?style=flat-square&logo=amazonwebservices&logoColor=c8ff00">
  <img alt="AWS Lambda" src="https://img.shields.io/badge/AWS_Lambda-0b0b0b?style=flat-square&logo=awslambda&logoColor=c8ff00">
  <img alt="DynamoDB" src="https://img.shields.io/badge/DynamoDB-0b0b0b?style=flat-square&logo=amazondynamodb&logoColor=c8ff00">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-0b0b0b?style=flat-square&logo=supabase&logoColor=c8ff00">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe_Connect-0b0b0b?style=flat-square&logo=stripe&logoColor=c8ff00">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-0b0b0b?style=flat-square&logo=githubactions&logoColor=c8ff00">
</p>

<sub>Also: Bedrock AgentCore · Guardrails · Strands Agents · MCP · RAG · LLM evaluation · FastAPI</sub>

### `03 /` Selected work

<sub>Click a project to expand it.</sub>

<details open>
<summary><b>01 — IRROPS ASSISTANT</b> &nbsp;·&nbsp; <code>DEPLOYED · AMAZON BEDROCK AGENTCORE</code></summary>
<br>

An agent that answers airline-disruption questions (delays, cancellations, refunds, bumping) from U.S. DOT regulations, with a citation for every rule it states.

- Claude on Amazon Bedrock with Strands Agents; retrieval over a vector index of 14 CFR; flight tools served over MCP
- Bedrock Guardrails on input and output, tuned over five versions: 16 of 17 attacks blocked
- Evaluation set with an LLM judge, which caught a retrieval bug that gave a wrong compensation amount
- Deployed on AgentCore Runtime with a least-privilege IAM role; load test of 120 requests, 0 errors, 5.4 s median, $0.024 per answer
- 55 tests in GitHub Actions CI

→ [Repository](https://github.com/yankah-julian/irrops-assistant)

</details>

<details>
<summary><b>02 — CRUZ CO</b> &nbsp;·&nbsp; <code>PUBLISHED · iOS + ANDROID</code></summary>
<br>

A delivery and non-emergency medical transport platform: customer app, driver app, admin dashboard, one backend. **Sole developer**, built for a client through Simpl-E.

- React Native (Expo) + TypeScript mobile apps, live on both stores
- Next.js admin dashboard, plus a Supabase backend (Postgres with row-level security, 18 Edge Functions)
- Payments, refunds, and Stripe Connect driver onboarding and weekly payouts
- Tests in GitHub Actions; developer docs and an operations runbook

Client code is private. &nbsp;→ [Case study](https://julianyankah.com/work/cruz-co) · Service: [App Store](https://apps.apple.com/us/app/cruz-co-service/id6752854712) / [Google Play](https://play.google.com/store/apps/details?id=com.app.cruzco&hl=en_US) · Driver: [App Store](https://apps.apple.com/us/app/cruz-co-driver/id6752856415) / [Google Play](https://play.google.com/store/apps/details?id=com.drive.cruzco&hl=en_US)

</details>

<details>
<summary><b>03 — LOTSPOTTER</b> &nbsp;·&nbsp; <code>KSU CAPSTONE · 2023</code></summary>
<br>

Real-time parking vacancy detection. I led the five-person team and built the AWS backend: Python Lambda functions behind API Gateway and the DynamoDB occupancy model. Teammates built the Raspberry Pi + OpenCV detection and the React Native app. We demoed it live at the KSU Computing Showcase and earned a funding offer.

→ [Repository](https://github.com/yankah-julian/lot-spotter) · [Case study](https://julianyankah.com/work/lotspotter)

</details>

<details>
<summary><b>04 — FRAUD SIGNALS</b> &nbsp;·&nbsp; <code>PRODUCTION · CONFIDENTIAL</code></summary>
<br>

At Associated Credit Union I co-built an in-house AI pattern-recognition system that flags suspicious and unusual account activity for frontline review before escalation. It's confidential, so it's described here rather than shown. Happy to talk through the approach.

</details>

### `04 /` Currently

- 🛠 Polishing the IRROPS Assistant on AWS
- 🏋️ Training for HYROX
- 🎥 Helping run the livestream on Eagles Chapel's media team
- 📖 Reading *American Psycho* (jury's still out)

<br>

<p align="center"><img src="./assets/footer.svg" alt="Built to hold up. Atlanta, 2026. Next build loading." width="100%"></p>
