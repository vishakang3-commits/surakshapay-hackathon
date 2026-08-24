# SuRakshaPay — Compliance & Regulatory Notes
### Research summary: RBI Digital Lending framework, Account Aggregator, and OCEN

*Prepared as supporting research for the iQOO Hackathon submission (Fintech & Commerce track). This is a working summary for a hackathon prototype, not legal advice — before any production launch, SuRakshaPay would need review by qualified legal counsel and formal partnership agreements with a regulated lender.*

---

## 1. Why this matters for Setu

Setu is a credit product, so it sits inside India's digital lending regulatory perimeter even at prototype stage. Understanding the rules early is what lets the pitch say "we designed around this" instead of "we'll figure it out later."

---

## 2. The core regulatory framework: RBI's Digital Lending rules

The RBI first issued its Guidelines on Digital Lending in September 2022, in response to a wave of predatory lending-app practices, and then consolidated and updated that framework through the **Reserve Bank of India (Digital Lending) Directions, 2025** (dated May 8, 2025), which is the current governing framework. Together, these establish the rules SuRakshaPay's Setu module would need to operate within.

**Key structural principle:** the framework recognizes two kinds of participants —
- **Regulated Entities (REs)** — banks, NBFCs, and similar RBI-regulated lenders, who bear full compliance responsibility.
- **Lending Service Providers (LSPs)** — apps/platforms (like SuRakshaPay would be) that partner with an RE to originate or service loans, but do not lend directly themselves.

This is exactly the position SuRakshaPay should take: **we are the LSP, not the lender.** A partnered NBFC or bank is the actual RE issuing credit. This avoids needing an NBFC license to build and pitch the product.

**Provisions most relevant to Setu's design:**

| Rule | What it means for us |
|---|---|
| **Disbursal directly to borrower** | Loan disbursal must go directly from the RE to the borrower's bank account — not routed through the LSP/app. Setu's flow should show funds moving RE → customer, not through SuRakshaPay. |
| **Repayments directly to the RE** | Similarly, repayments go straight to the regulated lender. SuRakshaPay/LSPs cannot collect loan charges or fees directly from the borrower on the RE's behalf. |
| **Key Fact Statement (KFS)** | Before loan execution, the borrower must receive a standardized KFS disclosing the full terms — most importantly the **Annual Percentage Rate (APR)**, which bundles interest *and* all fees (including any "membership fee") into a single, comparable cost-of-credit figure. |
| **All-in cost disclosure** | The APR must reflect the all-inclusive cost of the loan, including one-time charges like processing fees, though it can exclude contingent charges like penal charges for late payment. **This is the rule that directly governs Setu's 0.6%/month membership fee** — it must appear as part of the disclosed APR, not be marketed as separate from "0% interest." |
| **Cooling-off period** | Borrowers have a right to exit a digital loan within a minimum cooling-off period (three days for loans longer than seven days) by repaying only the principal and the applicable proportional APR, without penalty. Setu's skip/cancellation flow should account for this. |
| **Digitally signed documents** | KFS, loan summary, sanction letter, terms and conditions, and account statements must be digitally signed and sent to the borrower's verified email/SMS automatically upon loan execution. |
| **Data collection limits** | Digital lending apps are restricted from collecting unrelated data such as media files, call logs, and contact lists — relevant if Setu's onboarding asks for device permissions beyond what's needed. |
| **Credit bureau reporting** | Loans made through digital lending apps must be reported to Credit Information Companies (CICs), regardless of size or tenor. This is actually a feature for Setu's pitch: **on-time repayment through Setu can contribute to building a customer's formal credit file over time**, even though eligibility isn't gated on one. |
| **First Loss Default Guarantee (FLDG) restrictions** | If SuRakshaPay ever offers any credit-risk-sharing arrangement with its NBFC partner, such arrangements are strictly regulated — capped, structured through specific instruments, and must be disclosed publicly. Worth flagging as a "post-hackathon, needs legal structuring" item rather than something to model casually. |

**One line for the pitch, grounded in this research:**
> "Setu's 0.6% monthly membership fee is disclosed as part of a single blended APR in the Key Fact Statement, per RBI's Digital Lending Directions — we don't market it as separate from the loan's cost."

---

## 3. Account Aggregator (AA) framework — the consent layer

The AA framework is a separate RBI-enabled system (technical standards published November 2019) that lets a customer **consent to share their financial data** — bank statements, GST records, etc. — directly between regulated institutions, without the requesting app ever seeing raw statements or scraping data insecurely.

- **Sahamati** is the non-profit collective that operates and governs the AA ecosystem, helping fintechs plug in as Financial Information Users (FIUs).
- For Setu, this is the intended path for building eligibility signals **without asking the customer to upload bank statements manually or without SMS-reading**, which is both a better user experience and avoids the Play Store policy and data-collection issues that come with permissions-heavy apps.
- In the hackathon MVP, this is simulated with mock consented data; the production path is real AA integration.

---

## 4. OCEN — the credit layer

**Open Credit Enablement Network (OCEN)** is a complementary open API framework — sometimes described as doing for credit origination what UPI did for payments. It was proposed publicly in 2020 and is developed collaboratively across RBI, NPCI, and the Sahamati/iSPIRT/CredAll ecosystem.

- OCEN standardizes how **Loan Service Providers (LSPs)**, lenders, and Account Aggregators talk to each other via common APIs, so an app like SuRakshaPay could, in principle, route a single credit request to **multiple regulated lenders** competing to fund it, rather than being locked into one NBFC partnership.
- The AA framework acts as the **consent layer** (who can see what data), while OCEN acts as the **credit layer** (how a loan actually gets originated, offered, and disbursed) — they're designed to work together.
- Reference implementations like GST Sahay (invoice-based MSME lending) show the intended pattern: an LSP app, a borrower's consented financial data, and a marketplace of lenders — structurally very close to what Setu is trying to do for consumer/merchant small-ticket credit.

**Why this matters for scalability, not just compliance:** building toward OCEN from day one is what lets Setu's "scale beyond one lending partner" story be credible — it's citing existing public infrastructure, not inventing a private data-sharing pipeline that would need bespoke integration with every future partner.

---

## 5. Summary — what SuRakshaPay commits to, in plain terms

1. SuRakshaPay is a **Lending Service Provider**, not a lender; all credit is disbursed and collected by a partnered, RBI-regulated entity.
2. All-in cost of credit (interest + membership fee) is disclosed as a **single blended APR** in a Key Fact Statement, not marketed as "0% interest."
3. Customer financial data for Setu's eligibility check is sourced through **consent-based Account Aggregator flows**, not scraped SMS or uploaded documents.
4. Setu's underwriting logic is designed to be portable across multiple regulated lenders via **OCEN-style APIs**, rather than tied to a single proprietary partner integration.
5. Repayment history through Setu is reported to Credit Information Companies, so usage **builds** a customer's formal credit file rather than requiring one upfront.

---

*Sources consulted: RBI Guidelines on Digital Lending (Sept 2022) and Reserve Bank of India (Digital Lending) Directions, 2025; Sahamati and OCEN public documentation; third-party legal/industry summaries of the Digital Lending Directions. This document paraphrases publicly available regulatory summaries for hackathon research purposes and is not a substitute for reading the primary RBI circulars directly.*
