# treg.to pricing: Is there a subscription, what does one call cost, and how does the $1 free credit work? (Every billing rule, cap and refund condition)

treg.to has no subscription, no seats and no monthly minimum for tool calls. A team tops up a prepaid balance by card, and every catalog call served on treg's own provider accounts is deducted from that balance at the provider's own rate with 0% markup, a promise written into the terms of service. New verified accounts get **$1.00** of credit once. Rates in the live catalog start at $0.0001 per success for people and company data and reach $0.02 for structured extraction.

All prices, caps and terms below were checked against treg's public pages on **December 2, 2026**. The catalog figure, 141 providers and 4,200+ endpoints reachable through one token, is as of November 30, 2026.

> **If you are one developer or a small team:** claim the $1.00 credit, run one real workflow end to end, read the cost receipts it returns, then decide how much to top up. There is no plan to cancel and no monthly minimum to clear, so the trial costs you nothing but the run.
> 👉 [Start with the $1 free credit](https://go.treg.to/frvps)

## Every billing item treg lists, in one table

treg's pricing page does not show plans. It shows billing items, because usage is the only unit being sold. This table covers each item the official page currently describes.

| Billing item | How it works | Price or cap | Where to act on it |
| --- | --- | --- | --- |
| Prepaid balance | Metered catalog calls run on treg's shared provider keys and are deducted after each call | Provider's own rate, 0% markup | [Top up a prepaid balance](https://go.treg.to/frvps) |
| New-account credit | Granted once, on the first eligible team. Aliases on the same inbox share the one credit | $1.00 | [Claim the $1 free credit](https://go.treg.to/frvps) |
| Bring your own key (BYOK) | Register your team's provider key and treg uses it instead of the shared key | Never metered | [Register your own provider key](https://go.treg.to/frvps) |
| Your own tools and connected accounts | Team-registered tools, skills, vendor CLIs, plus Google Analytics, Search Console, Google Ads, Business Profile | Never metered (X via treg's own app is the exception, billed per call) | [See which tools bill and which don't](https://go.treg.to/frvps) |
| Free public routes and free-listed tools | Tools on a verified free route, and catalog tools marked free, such as Greenhouse, Lever and Ashby job boards | $0.00 | [Browse the free-tier catalog](https://go.treg.to/frvps) |
| Archived repeat answers | After your team's first call on a question, an answer served from treg's archive | One tenth of the price, opt-out available | [Turn archive reuse on or off](https://go.treg.to/frvps) |
| Generation tasks (video, image) | Price reserved up front, settled on success, hold released in full on failure or moderation block | Full listed price held, then released | [Review generation pricing](https://go.treg.to/frvps) |
| Routed tools | Bills the provider that answered, plus any earlier provider that charges for misses | Whole attempt capped at $1 by default | [Set a per-call ceiling](https://go.treg.to/frvps) |
| Idempotent retries | Same `Idempotency-Key` returns the stored answer instead of re-running | $0.00 | [Read the retry rules](https://go.treg.to/frvps) |
| Enterprise SSO add-on | A monthly subscription described in the terms and billing code | Price not published | [Check current billing details](https://go.treg.to/frvps) |

The enterprise SSO add-on is the only subscription in the documentation. Its price does not appear on any public page, so anyone who needs SSO has to ask. For tool calls there is nothing tiered to compare: the terms state that any future subscription plan would be announced in advance and require your explicit agreement.

## How one call gets priced

Four billing units appear across the catalog, and the tool page tells you which one applies. A tool can bill per call, per returned row, per successful answer, or per target like a domain or a keyword. Per-row pricing scales with the `limit` you send, so a generous limit multiplies the charge rather than the value.

Every tool page shows its rate before you call, and `catalog_get` returns the same rate to your agent along with its source and the date it was last checked. After the call, the response carries an `X-Treg-Cost-Micro` header, or `cost_usd` under MCP, and the Dashboard's Activity page shows what each call actually settled at.

Misses behave differently depending on the unit. On a per-success tool, an invalid, empty or catch-all outcome settles at $0.00. On a per-call tool, every call costs whatever comes back. That single distinction drives most of the bill shock people report with data APIs, and it is why the same enrichment job can cost $3.62 at one vendor mix and $2.33 at another.

Failed calls are the one place where treg's own documentation disagrees with itself. The operating guide says a 4xx or 5xx relayed from the provider costs nothing. The integration guide adds that a per-call tool can bill a 4xx caused by your own bad input. Treat it as usually free, with your own malformed requests as the possible exception.

On routed tools (treg's own wrappers that pick among several providers), you pay the provider that answered plus any provider tried earlier that charges for misses, and the whole attempt stops at a $1 ceiling by default. A retry carrying the same `Idempotency-Key` returns the stored answer for free.

## What the receipts actually settled at

treg publishes run receipts from its own ledger rather than rate-card estimates. These are the four on the pricing page, and they are the most useful numbers on the site because they show call cost and usable-result cost side by side.

**Lead enrichment.** 50 companies went in, a filtering step cut them to 27 before any paid call, and 20 verified leads came out. Total metered: **$2.33**, or **$0.12 per usable lead**. The first run of the same filter without the gate cost **$3.62 for 27 rows**, which is the clearest argument for filtering before you pay. Miss handling varied by vendor: Hunter, Kitt and LeadMagic settled every miss at $0.00, while Findymail billed all 27 calls at list rate including 7 misses.

**SEO keyword demand.** 50 keywords expanded for **$0.11** total: $0.018 for ideas, $0.09 for volume, $0.0012 for trend. Volume was billed per request, not per keyword, so 50 keywords cost one fee.

**Ad library pull.** 20 Meta ads and 17 Google ads for Notion. The Meta calls ran on the team's own Apify key and cost nothing. The Google call on treg's shared key metered at **$0.015**. At the shared-key rate, Meta would have been about $0.105 for a probe plus 20 ads.

**Instagram creator discovery.** 25 fitness creators, including profiles and posts, for **$0.20** total ($0.15 discovery, $0.025 profiles, $0.024 posts), or **$0.008 per creator**. Discovery bills per creator returned, and a zero-match page is free.

## Starting rates by platform, and why they spread so wide

The catalog's platform pages show entry prices, rendered from the live catalog. Every tool still carries its own rate.

| Platform | Tools | Entry price |
| --- | --- | --- |
| People & contact data | 334 | from $0.0001/success |
| Company data | 312 | from <$0.0001/result |
| Douyin (TikTok China) | 286 | from $0.001/call |
| Open web & SEO data | 243 | from <$0.0001/result |
| TikTok | 192 | from $0.0005/call |
| Instagram | 187 | from $0.0007/success |
| Google Keyword Data | 174 | from $0.00012/call |
| YouTube | 168 | from $0.0009/success |

Those entry prices hide an 80x spread on a single job. Extracting one web page:

| Provider | Listed rate |
| --- | --- |
| treg.web.extract (routed across 15 providers, own keys first) | $0.00025/success |
| Crawl4AI | $0.00025+/success |
| Context.dev | $0.00253/success |
| Olostep | $0.002/call |
| Firecrawl | $0.005/success |
| ScrapeGraphAI (structured extraction) | $0.02/success |

Backlink anchor text shows the same pattern: $0.000179 per success on treg's routed tool, $0.0005 per result at Serpstat, $0.004 per call at Majestic, $0.00667 per result at Moz, $0.024 per call at DataForSEO. And TinyFish's browser agent `web.agent.run` ranges from **$0.016 to $8 per success** inside one tool, depending on the task.

That is why "how much does treg cost" has no single answer. The platform sets the billing mechanics and adds nothing to the rate. Which provider your agent picks is where the money goes.

## What never touches your balance

Anything already yours is free. Calls on your team's own provider keys are never metered, because your key is used first. Your team's registered tools, skills and vendor CLIs are free. Connected accounts (Google Analytics, Search Console, Google Ads, Business Profile) are free, with one exception: an X connection made through treg's own X app bills per call, because X charges the app owner.

There is a trap in the BYOK rule worth knowing before you rely on it. If your key returns a 401, 402, 403 or 429, treg retries once with its own key and deducts from your balance, unless you switch that fallback off. An expired key on a scheduled job can quietly start spending prepaid credit.

Free public routes and tools the catalog lists as free also cost nothing, including company job boards on Greenhouse, Lever and Ashby.

## Caps and circuit breakers

Six separate limits can stop a run, and they are set by different parties. This is the part most pricing write-ups skip, and it is what actually bites at 2am.

| Limit | Who sets it | What happens at the limit |
| --- | --- | --- |
| Prepaid balance | Your top-ups | Metered calls stop with a **402** until you top up. Own-key calls and your own tools keep working |
| Team daily ceiling | treg. Its support page lists a default of **$5 a day per team** | Metered calls are refused until the daily reset |
| Member daily spend limit | Team admin | That member's metered calls are refused until 00:00 UTC |
| Per-call ceiling | Your agent, via the `X-Treg-Route-Max-Cost` header | A call whose reservation would exceed it is refused before anything is charged |
| Agent token limits | Team admin at token creation | The token can call only the selected tools, up to its cap |
| Per-customer daily cap | Your backend, by tagging calls with a customer ID | Further calls for that customer are refused. treg calls these caps advisory, since concurrent calls can overshoot |

The $5 daily default appears on treg's support page, not on the pricing page, so treat it as a documented default rather than a contractual promise. The 402 behaviour is the one to plan around: an agent running on shared keys stops dead when the balance empties, while a BYOK or own-tool workload keeps running on the same account. If you need the reverse (spend first, stop later), set the per-call ceiling in your agent rather than relying on the balance.

👉 [Top up and set an auto top-up cap](https://go.treg.to/frvps)

## Top-ups, bonus credit and the minimum nobody publishes

Funding runs through Stripe, either with `treg topup` or from the dashboard's Team → Billing page, and every top-up generates an invoice. Automatic top-up only activates when a team admin turns it on and agrees to the amount. It refills below a threshold, can carry a monthly cap, and disables itself after repeated card failures.

The minimum top-up is not stated on any public page. treg's open-source code defaults to a **$10 minimum** and a **$2,000 maximum per top-up**, suggests $10, $50, $100 and $200 in the interface, and adds **5% to 15% bonus credit** on top-ups of $50 or more. That bonus is issued as promotional credit and is never refunded. The hosted service's actual settings are not published, so check the figure on your own billing page before you commit an amount.

Teams without an account can also pay for a single catalog call in stablecoin through MPP or x402. Unused value stays as credit for that payer's later calls and is not returned as cash.

## Refunds and what the terms actually promise

The terms of service were last updated **November 20, 2026**. They do not say whether unused purchased balance can be refunded. They do say clearly that promotional, bonus and referral credit can never be refunded or cashed out.

Some charges roll back automatically. Failed or moderation-blocked generation tasks release their full hold, and an idempotent retry costs nothing. Billing disputes go to **dev@treg.to**.

Before you top up a large amount, confirm two things: the minimum and bonus terms shown on your own billing page, and whether your team wants the archive-reuse discount on, since it changes what a repeated question costs.

👉 [Check the current billing page before you top up](https://go.treg.to/frvps)

## Who should not use treg

Two cases where a different product fits better, described without links.

If you want language model spend and tool spend on the same prepaid balance, plus an account-level monthly hard cap, **Locus Pro** is built around that. It meters OpenAI, Anthropic and Gemini models alongside data and search tools, sends spend and low-balance email alerts, puts per-call and per-run credit caps on agent keys, and offers plans that include monthly credit. treg deliberately does not sell model tokens.

If you want finished LinkedIn outbound rather than infrastructure, **GTM Plays** is a product at a different layer: Pro at $149 a month with a 7-day trial, running intent-signal discovery and message sending from your own account. treg's catalog includes publishing tools, but it has no outreach product of its own.

Two Product Hunt comments are the only user quotes worth citing here. One reviewer wrote that "seeing the price per call before running it meant no surprise bill at the end of the month." Another said they "spent less than $1 and got some really useful analytics for tiktok, ig, plus a solid best practices breakdown." That is two specific comments, not a consensus.

## The decision rule

If you already run an agent (Claude Code, Codex, any MCP client) and the bottleneck is reaching 4,200+ data and tool endpoints through one token, start with the $1.00 credit and one real workflow. Read the receipts. If your usable-result cost lands where you expect, top up $50 to capture the bonus credit tier, set a per-call ceiling in the agent, and register your own keys for the two or three providers you lean on most so those calls stop being metered at all.

If you need model tokens in the same balance, a hard account-level monthly cap, or a finished outbound product, this is the wrong layer and the two alternatives above are the honest answer.

One last check before you fund an account: whether the tools your workflow depends on bill per call or per success. That single column in the catalog determines whether your misses are free or expensive.

👉 [Open a treg account and use the $1 credit](https://go.treg.to/frvps)
