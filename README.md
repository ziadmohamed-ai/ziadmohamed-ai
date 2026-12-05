<h1 align="center">Ziad Mohamed</h1>
<p align="center"><b>AI Automation Engineer</b><br>n8n &middot; PostgreSQL &middot; Supabase &middot; JavaScript &middot; AI Agents</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ziadmohamed-ai/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ziadautomation.ai@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://youtu.be/YoO-eJfvpjM"><img src="https://img.shields.io/badge/Demo-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Demo"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Based%20in-Egypt-lightgrey?style=flat" alt="Egypt">
  <img src="https://komarev.com/ghpvc/?username=ziadmohamed-ai&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views">
</p>

---

### About

I focus on the backend side of AI automation. My systems run on n8n, JavaScript, OpenAI, and REST APIs, using PostgreSQL and Supabase underneath to track conversation state and prevent duplicate records.

Most of my work covers bilingual Arabic and English WhatsApp customer support, appointment booking, and lead qualification workflows. I keep core booking and database writes separate from the AI layer so workflows follow strict database rules and hand off cleanly to a person whenever a request falls outside what the AI should handle.

### Featured projects

#### [ClinicOS: WhatsApp AI Receptionist and Appointment Engine](https://github.com/ziadmohamed-ai/ClinicOS-WhatsApp-AI-Engine) ([demo video](https://youtu.be/YoO-eJfvpjM))
Open-source bilingual Arabic and English WhatsApp booking reference engine built on synthetic demo data. Runs a 30-node n8n workflow backed by 11 PostgreSQL tables with session-scoped RLS, 33 parameterized PL/pgSQL RPCs, GiST slot-level locking, raw-byte HMAC-SHA256 webhook verification, a `FOR UPDATE SKIP LOCKED` outbox, human handoff, and CI-verified PostgreSQL 17 integration tests plus a 270-case JS guardrail test suite.
`n8n` `Supabase` `PostgreSQL` `OpenAI` `WhatsApp Cloud API` `JavaScript`

#### [Real Estate WhatsApp Lead Automation](https://github.com/ziadmohamed-ai/real-estate-whatsapp-lead-automation) ([walkthrough video](https://youtu.be/A774L_G5KpU))
Architecture and 5-minute walkthrough of an n8n WhatsApp lead intake workflow where an AI agent handles conversation while fixed database rules control validation, phone-keyed lead tracking, and message deduplication.
`n8n` `WhatsApp Business Cloud API` `Supabase` `PostgreSQL` `AI Agent`

### How I build

- **Deterministic core and AI at the edges** Validation, deduplication, state changes, and timestamps stay in database and workflow rules while the model handles language and intent.
- **Idempotency first** Duplicate webhook deliveries never create duplicate records or double bookings.
- **Safe fallbacks** Out-of-scope or uncertain requests hand off cleanly to a human with stale-turn suppression.
- **Test failure cases** Automated CI tests verify clean-room SQL migrations, concurrent booking locks, RLS isolation, HMAC verification, and 270 JS guardrail scenarios.

### Tech stack

<p>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat&logo=whatsapp&logoColor=white" alt="WhatsApp">
</p>

| | |
|---|---|
| **Automation** | n8n, Webhooks, REST APIs, Error Handling, Data Validation |
| **AI** | AI Agents, OpenAI API, Prompt Engineering, Voice Transcription |
| **Data** | PostgreSQL, Supabase, SQL, PL/pgSQL, Row-Level Security |
| **Integrations** | Meta WhatsApp Cloud API, Webhook Security (HMAC-SHA256) |
| **Languages** | JavaScript, SQL |

### Contact

Message me on [LinkedIn](https://www.linkedin.com/in/ziadmohamed-ai/) or email [ziadautomation.ai@gmail.com](mailto:ziadautomation.ai@gmail.com) if you want to talk about an automation system.
