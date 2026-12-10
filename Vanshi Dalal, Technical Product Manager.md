# Vanshi Dalal

Technical product manager who wrote production code first.

I own the parts that are easy to hand off: API contracts, data models, retrieval quality and cutover sequencing. I’ve built across e-commerce, enterprise SaaS, security infrastructure and AI search.

[Decisions](#decisions) [Work](#work) [Toolkit](#toolkit) [Contact](#contact)

## A wrong answer costs more than no answer

In the natural-language search I shipped, a low-confidence query about eligibility returns ranked links, not a generated answer. A golden-question set is re-run before each release. Answer acceptance rose from 58% to 81%, and zero-result searches fell from 22% to 7%.

Try the rule: how confident is the system? 40% confidence: show ranked links and let the member check the source.

Illustration only. The 70% floor here is an example, not the production setting.

### Test before building

A concierge test on eligibility rules stopped a rules-engine build that would have taken most of a quarter.

### Spec the failures

Retries, idempotency and third-party outages are written into the integration spec, not filed as bugs three sprints later.

### Migrate by member risk

In a legacy platform rebuild, registration and renewals go first and admin tooling goes last.

## Work

### Nexplay Secure

Technical Product Manager\
Sep 2025 to now

Sports and membership platforms for US clients, including an end-to-end replatform and AI search. Also security and network products: SD-WAN, managed Wi-Fi, MDR/EDR and Zero Trust.

### Makse Group

Technical Product Manager\
May 2024 to Sep 2025

Finance and HCM apps on the Workday Marketplace, across two squads. Automated approval workflows cut turnaround by 40%.

### Astound Digital

Software Engineer\
Aug 2021 to Apr 2024

E-commerce for Skechers, Nike and Under Armour. Built seven storefront modules, integrated Apple Pay, Razorpay and Stripe, and ran checkout A/B tests.

### IIHT

Software Engineer Trainee\
Jan to Jun 2021

A CNN image classifier served through Flask on GCP, and a Python web-scraping pipeline.

## Toolkit

### Discovery

JTBD and switch interviews, opportunity solution trees, concierge and Wizard-of-Oz tests, Kano.

### AI products

Retrieval design, evaluation sets, hallucination guardrails, human review, cost and latency trade-offs.

### Hands-on

Python, Flask, Django, JavaScript, MongoDB, SQL, GCP, TensorFlow, REST API design.

### Education

MBA in International Business and Finance, IIT Patna (pursuing, 2022 to 2027). M.Sc. and B.Sc. in Computer Application and IT, Indus University.

## Let’s talk

[vanshid1904@gmail.com](mailto:vanshid1904@gmail.com)

[LinkedIn](https://www.linkedin.com/in/vanshid/) [GitHub](https://github.com/vanshid) [Medium](https://medium.com/@vanshid) [Substack](https://substack.com/@vanshid)