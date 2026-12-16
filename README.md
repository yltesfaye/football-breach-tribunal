# Financial Breach Tribunal

> **AI-simulated analysis, not a real ruling.** Everything in this repository was written by AI models role-playing the participants in a mock football disciplinary hearing. It is not legal advice, not a statement by the Premier League, Manchester City or any real person, and not the outcome of any real proceedings. The real sanctions process in *Premier League v Manchester City* is separate and ongoing.

A multi-agent "sanctions hearing" for football financial breaches. Two opposing counsel argue, three independent experts report and deliberate with each other, and the panel agrees a sanction together, ruling on each side's arguments and recording any dissent.

The first case run through it: **Manchester City's 115 charges** (114 found proven by the Independent Commission on 29 September 2026). → [Read the result](results/2026-10-07-man-city/)

## The participants

| Seat | Role |
|---|---|
| **Counsel for the league** | Prosecuting King's Counsel, instructed to seek the harshest sanction: expulsion and relegation to League Two, a very large fine and a 200-point deduction. |
| **Counsel for the club** | Defending King's Counsel. Reserves the club's appeal and pleads for leniency: a fine only, or at most a modest suspended deduction. |
| **Sports Expert** | Former Premier League director of football. Scale against revenue and past breaches, advantage gained, harm to rivals, and what each sanction does to the season. |
| **Legal Expert** | King's Counsel in football regulation. Rules, jurisdiction, precedent, cooperation credit and appeal risk. |
| **Financial Expert** | Fraud silk and chartered forensic accountant. Money flows, sham contracts, related-party sponsorship, concealed pay and how dishonesty is weighed. |

There is no judge. The three experts decide together as equals.

## How a hearing runs

```mermaid
flowchart TD
    E[Case + evidence file + precedent library] --> S1
    subgraph R1[Round 1 · Opening submissions]
      S1[League counsel] 
      S2[Club counsel]
    end
    E --> S2
    R1 --> R2
    subgraph R2[Round 2 · Opening reports]
      O1[Sports Expert]
      O2[Legal Expert]
      O3[Financial Expert]
    end
    R2 --> R3
    subgraph R3[Round 3 · Deliberation]
      D1[Each expert answers the other two by name and revises their sanction]
    end
    R3 --> R4
    subgraph R4[Round 4 · Replies]
      P1[Both counsel answer the panel's deliberation and each other]
    end
    R4 --> R5[Round 5 · Joint decision, vote and any dissent]
```

The joint decision follows a fixed method: findings, categorising the breaches (overspending, dishonest accounting, obstruction), seriousness, cooperation, entry points, aggravation and mitigation, totality, form and timing, and a fairness check. The fairness check covers consistency with precedent, whether a club of any size would get the same sanction, whether the breach still paid, deterrence, harm to innocent third parties, and survival on appeal.

**Cooperation is treated as a dividing line.** Chelsea self-reported and received a fine with no points; Everton and Forest faced no non-cooperation charges and got credit for admission; Leicester refused to provide accounts and got none. The panel must address this expressly.

When the record grows too long to send in one request, a "clerk" step condenses earlier documents, keeping figures and positions. Every document is kept so an interrupted hearing can resume.

## What's in the repo

| Path | Contents |
|---|---|
| [`app/tribunal.html`](app/tribunal.html) | The whole app in one page: UI, prompts, precedent library and orchestration. |
| [`prompts/`](prompts/) | Every role's instructions, extracted as readable text. |
| [`evidence/`](evidence/) | The evidence file used for the Man City run, compiled from public reporting with links. |
| [`results/`](results/) | Full transcripts of each hearing, one file per document. |

## Running it

The page calls Claude through the Claude app's artifact runtime (`window.claude.use("sample")`), so it only works when opened inside Claude. Opened directly from GitHub or a file, it loads but the **Convene the panel** button won't run.

- **Live version:** https://claude.ai/artifact/KePJ2dcDdoDDuqBh5yFr7m (only works if the owner has shared it).
- **To run it elsewhere,** replace the `sample()` calls with calls to the Anthropic API through your own small backend. Never put an API key in the page itself.

A full hearing is about 11 long model calls plus condensing, so it takes a while and uses a fair amount of usage.

## Limitations

- The agents cannot browse. Current facts reach them only through the evidence file, and their own knowledge may be out of date.
- Precedent figures for Birmingham, Reading, Derby's breakdown and Juventus's UEFA exclusion were added from general knowledge rather than a checked source. Verify before relying on them.
- Advocates are instructed to be one-sided. Agents sometimes state assumptions (for example dates of later events) as if they were facts; treat anything not in the evidence file as unverified.
- Condensed documents lose detail by design.

## Sources

The evidence file lists its sources with links. Precedent research drew on the Premier League's own statements and on reporting and commentary from Sky Sports, CBS Sports, Al Jazeera, Sports Mole, ToffeeWeb, ICIJ, Flashscore, Goal, 39 Essex Chambers, 2 Hare Court and Secretariat.

## Licence

[MIT](LICENSE). Built with Claude.
