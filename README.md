# Joe Watzig

I build software by writing down what it has to do, letting AI agents build it, and making tests decide when it's done. Grok agents are in that loop every day. Before this I spent about ten years selling custom stainless equipment to breweries, food and pharma plants, which mostly meant turning what a customer wanted into specs a shop could build. Turns out that's most of this job too.

Portland, Oregon. My working repos are private, so this is the public view.

## Pharmacist scheduler

A group of pharmacies near me still schedules its pharmacists on paper: who covers which store, who's licensed in which state, who's off, and who can drive how far. One sick call and the puzzle starts over.

So I built a scheduler around their actual rules. You plan the month on one grid, and it flags gaps, double bookings and anyone placed where they aren't licensed. Hit **Find cover** and it offers the fewest changes with the shortest drives, and shows what each one would break. It's a single HTML file that runs offline: no server, no login, nothing leaves the computer.

654 unit tests, browser tests in Chromium and WebKit on every pull request, and 66 merged pull requests in its first five weeks. Built and tested; not in use yet.

![Month grid for 11 stores with gaps and rule problems marked](screenshots/scheduler-month-grid.png)
*A month for 11 stores. Every gap, double booking and license problem is flagged as you plan.*

![Find cover panel with ranked options, drive times and an Accept button](screenshots/scheduler-find-cover.png)
*Find cover: ranked fixes with drive times. One click to accept, one to undo.*

<details>
<summary>Two more screenshots</summary>

![A pharmacist flagged "Not licensed" at a store](screenshots/scheduler-license-flag.png)
*Put someone where they aren't licensed and it's flagged on the spot.*

![A pharmacist's profile with licensed states, home store, usual week and mileage](screenshots/scheduler-pharmacist-licenses.png)
*Each pharmacist's licenses, home store, usual week, time off and mileage.*

</details>

All stores and people in the screenshots are invented.

## Homebox

Our family papers live on a small server at home that AI assistants can work in, without being handed everything.

```mermaid
flowchart LR
  P["New paper"] --> C["Cabinet<br/>everyday papers"]
  P --> S["Safe<br/>IDs, tax, bank, medical"]
  C -->|"full text"| A["AI assistants"]
  S -->|"summary card, masked copy"| A
```

- Everyday papers go in the **Cabinet**. It's encrypted. Assistants can file, find and rename, but nothing gets deleted for good without me.
- Sensitive papers go in the **Safe**. The server can't open it by itself. Assistants get a summary card and a masked copy, with numbers cut to the last few digits.
- If a paper says "ignore your instructions," the assistants treat it as text, not an order.
- Encrypted backups every night, and a restore test every month.

Next up: scoring models against an invented family with known answers, so I can swap in a better model the day one scores higher. I'm not publishing how the locks work.

## Job-search helper

Twice a week it collects postings from job alerts and company career pages, throws out anything under my pay floor, and scores the rest for ghost jobs: not on the company's own careers page, reposted for months, pay too good to be true, scam tells. A second lane runs a separate search in a different field, with its own database, so the two never mix. If a run quietly fails, I hear about it the same day.

## How it runs

A few Grok Bot agents plan, research and red-team the work. A second AI model reviews the code. I approve anything that matters. They hand work off through written notes in the repo, so nothing depends on anyone's memory and every decision leaves a trail.

It catches things. Before this page went up, the review noticed that the first screenshots, with every name swapped out, still matched the real stores' opening days. They were reshot on a fully invented set.

## Why Grok for Builders

Next I want the job screening running on the Grok API alongside the collector, and Grok as one of the models Homebox scores. I'm also a different kind of Grok Build user: I write requirements and check results instead of typing code. I'll tell you straight where that works and where it breaks.
