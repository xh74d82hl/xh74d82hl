# Software for people who would rather check twice than apologise once.

I build small tools around Italian accounting: statutory audit, supervisory bodies, balance sheets. The two below are MIT-licensed, depend on very little, and say out loud what they have not verified. The KPI analyzer computes on your own machine; Francesco runs inside the agent you already use.

## Start here

### [francesco](https://github.com/xh74d82hl/francesco)

An agent skill for statutory audit and accounting checks. Francesco is the persona the skill speaks as: 35, round glasses, a distant stare. He is not a genius and does not try to be: he ties out the numbers, then ties them out again, in case they moved.

- Follows an audit engagement from the first document to the final report.
- Works for Italian supervisory bodies, *collegio sindacale* and *sindaco unico*: quarterly checks, minutes, annual report.
- Keeps regulation by jurisdiction, taken from official sources and dated. What has not been checked is labelled as not checked.
- Asks only the necessary questions. All of them.

Your documents are read by the model of the agent you run it in. If that is a cloud service, they leave your computer.

### [italian-gaap-kpi-analyzer](https://github.com/xh74d82hl/italian-gaap-kpi-analyzer)

A Rust and Axum web app that computes KPIs from balance sheets in the layout of art. 2424 of the Italian Civil Code. Pick the indicators, type in the balance sheet, read the results.

Balance sheet only: no income statement, no file import. Check a formula before you quote its result.

## Also here

- [riconciliazione_contabile](https://github.com/xh74d82hl/riconciliazione_contabile): checks bank statements against ledger accounts. Deterministic PDF parsing, automatic matching, FastAPI web interface, fully local.
- [reminder_backend](https://github.com/xh74d82hl/reminder_backend): FastAPI backend that sends business reminders by email, SMS and WhatsApp, for accounting firms and service businesses.
- [hermes-vps](https://github.com/xh74d82hl/hermes-vps): reproducible, hardened VPS setup for a self-hosted Hermes agent, with a daily 07:00 brief.
- [Business_intelligence_for_SMEs](https://github.com/xh74d82hl/Business_intelligence_for_SMEs): rebuilds and analyses a company's internal accounting data, looking for insight for the business and its stakeholders.

There are also older notebooks and experiments with little or no description. They are public; they are not promises.

Forks on this profile are other people's work, kept for reading. The credit is theirs.

## House rules

1. A number without a source is an opinion.
2. If it has not been verified, it says so.
