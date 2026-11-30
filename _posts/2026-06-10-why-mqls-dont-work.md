---
redirect_from:
  - /2008/11/11/customer-retention-metrics/
layout: blog-post
title: "The MQL Was Always a Fiction"
meta_title: "MQL vs SQL: Why Marketing Qualified Leads Don't Work | Tangyslice"
description: "The MQL wasn't killed by bad campaigns. It was a metric the system gamed from the start. Here's why the numbers never matched the pipeline."
og_title: "The MQL Was Always a Fiction"
og_description: "Strong MQL numbers, weak pipeline. Every marketing leader has felt it. This post explains why the metric was broken before your campaigns were."
date: 2026-06-10
last_modified_at: 2026-11-24
author: tim-dailey
read_time: 5
thumb: /assets/img/blog/why-mqls-dont-work-thumb.webp
og_image: /assets/img/blog/why-mqls-dont-work-og.webp
faq:
  - q: "What is a marketing qualified lead (MQL)?"
    a: "A marketing qualified lead is a contact who has met a behavioral threshold — page visits, content downloads, lead score — indicating readiness for sales follow-up. The concept was developed alongside early marketing automation platforms as a filter between raw contact volume and the sales team."
  - q: "Why do marketing qualified leads not predict revenue?"
    a: "MQL scoring systems cannot reliably distinguish genuine purchase intent from casual interest. A contact downloading content to solve an urgent problem and one downloading the same content out of passing curiosity receive the same score. Without a signal that maps to actual buying behavior, MQL volume and closed pipeline consistently diverge."
  - q: "What is the difference between an MQL and a SQL?"
    a: "A marketing qualified lead has met a marketing-defined behavioral threshold. A sales qualified lead has been reviewed by a salesperson and confirmed to have genuine purchase potential. The MQL-to-SQL conversion rate in B2B SaaS averages around 13%, reflecting the gap between what marketing counted and what sales could actually use."
  - q: "When did MQLs stop working as a reliable demand metric?"
    a: "The decline accelerated with the convergence of AI-powered research replacing search for discovery, inbox saturation reducing email engagement, and content saturation degrading the quality of behavioral signals. By the early 2020s, most inbound motions were generating contact volume without the signal quality that made MQL scoring meaningful."
  - q: "What should replace MQLs in B2B marketing?"
    a: "More reliable signals include direct inbound from AI-assisted research, peer referrals from community channels, intent data tied to specific buying behavior, and pipeline conversations initiated by warm introduction rather than cold nurture. The shift is from measuring form fills to tracking the quality of first contact."
  - q: "How do marketing automation platforms inflate MQL counts?"
    a: "Marketing automation platforms are typically priced on contact volume. This creates a structural incentive to define MQL thresholds broadly enough to generate high counts regardless of quality. The platform earns more revenue as your contact list grows, not as your pipeline closes — a misalignment that produced a decade of dashboards that looked healthy while pipelines underperformed."
---

A marketing qualified lead is a contact who has shown enough behavioral interest — visiting certain pages, downloading content, hitting a lead score threshold — to be flagged as ready for sales follow-up. Marketing qualified leads were designed to solve a real problem: sales teams were drowning in unqualified contacts, and marketing needed a filter. For a window of time, the system worked.

That window closed long before most teams admitted it.

## MQL vs SQL: the difference at a glance

A **marketing qualified lead (MQL)** is a contact marketing has flagged as interested, based on behavior such as page visits, downloads, and lead score. A **sales qualified lead (SQL)** is a contact a salesperson has reviewed and confirmed as a real buying opportunity, usually with a known need, budget, and timeline. The MQL measures interest; the SQL measures intent.

<div class="table-scroll">
<table>
  <thead>
    <tr><th scope="col"></th><th scope="col">MQL</th><th scope="col">SQL</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Who qualifies it</th><td>Marketing, usually automatically</td><td>Sales, after a conversation or review</td></tr>
    <tr><th scope="row">Based on</th><td>Behavior and lead score: visits, opens, downloads, and form fills</td><td>Confirmed need, authority, budget, and timing</td></tr>
    <tr><th scope="row">What it tells you</th><td>Someone is paying attention</td><td>Someone may actually buy</td></tr>
    <tr><th scope="row">Next step</th><td>Nurture, or hand to sales for follow-up</td><td>Opportunity created in the pipeline</td></tr>
    <tr><th scope="row">Typical conversion</th><td>About 13% of B2B SaaS MQLs become SQLs</td><td>About 25 to 30% of SQLs close</td></tr>
  </tbody>
</table>
</div>

That 13% is the whole story in one number. Most of what marketing counted as demand never became something sales could use. The rest of this post explains why the MQL was broken from the start, and what to measure instead.

## Where the MQL came from

The MQL emerged alongside the first wave of marketing automation platforms in the early 2000s. Eloqua, then Marketo, then HubSpot gave marketing teams the ability to track contact behavior at scale: which pages someone visited, which emails they opened, which assets they downloaded. Lead scoring turned that behavioral data into a number. When the number hit a threshold, the lead went to sales.

The logic was sound. A contact who had visited your pricing page three times and downloaded two case studies was more likely to buy than someone who clicked an ad once. Behavioral data was a genuine signal. The problem was not the concept. It was what happened once the concept became a number someone was measured on.

## How a diagnostic became a target

There is a principle in economics called Goodhart's Law: when a measure becomes a target, it ceases to be a good measure. The MQL is B2B marketing's clearest example of it.

Once marketing teams were held accountable for MQL volume, the incentive shifted from finding buyers to manufacturing leads. Gated assets multiplied. Forms went up everywhere. Lead scoring thresholds quietly came down. Content was produced not because it answered a real question but because it generated a download. The MQL count went up. The pipeline did not follow.

Every marketing leader reading this has felt the specific discomfort of presenting strong MQL numbers to a sales team that was not seeing the same signal in their pipeline. The metrics said one thing. The market said another. Most teams blamed sales follow-up speed. The simpler explanation was that the leads were never real.

## The math that never added up

Industry benchmarks put MQL-to-SQL conversion rates at roughly 13% for B2B SaaS. SQL-to-close rates run around 25 to 30%. Run those numbers on 500 MQLs a month: approximately 65 reach sales-qualified status, and somewhere between 15 and 20 close.

Those numbers only work if the MQLs contained real buying signals to begin with. In practice, many did not. A contact who downloaded a checklist because they have an urgent problem right now and a contact who downloaded the same checklist because it appeared in a search and looked useful are both MQLs under most scoring systems. The form field that distinguishes them does not exist.

What the dashboard showed was volume. What the volume actually contained was a mix of genuine interest, casual curiosity, competitor research, students, and people who entered a work email once by mistake. The system had no reliable way to tell them apart. It counted them all the same.

## Why the platforms needed it to survive

The MQL's longevity was not accidental. The platforms tracking and reporting MQL counts had a financial interest in keeping the metric alive and growing.

Marketing automation pricing is built on contact volume. More leads in the system means more contacts, a higher subscription tier, and more revenue for the platform. This is the [Agency/SaaS Industrial Complex](/blog/agency-saas-industrial-complex/) operating in one of its most direct forms: the tool measuring your marketing performance is priced to reward you for generating more contacts, regardless of quality.

HubSpot does not make more money when your pipeline closes. It makes more money when your contact list grows. Marketo does not benefit from helping you identify which 10% of your MQLs are worth pursuing. It benefits from helping you generate more of them. The incentive was never aligned with your outcome. It was aligned with your volume.

## What a real demand signal looks like

A real demand signal in 2026 looks different from a form fill. It looks like [a buyer who found you through an AI search result](/blog/new-b2b-buyer-behavior/) and arrived already knowing your positioning. It looks like a referral from a peer community where your name came up without prompting. It looks like a sales call where the prospect has already read your [customer stories](/services/#advocacy) and is asking about implementation timelines, not product basics.

None of these show up in a traditional MQL dashboard. Most of them never fill out a form. They live in the [dark funnel](/services/#demand) — the channels where B2B buying decisions actually form, invisible to legacy attribution models and uncountable in the metrics the complex built to track them.

This is what the MQL obscured for twenty years: real demand was always more selective, more peer-influenced, and harder to manufacture than the platforms wanted you to believe. The form fill was a proxy. The proxy became the goal. The goal stopped connecting to revenue long before most teams were willing to say it plainly.

## What were you actually building when you built the funnel?

If your pipeline has stopped reflecting your MQL numbers, it's not a campaign problem.

Tangyslice works with lean tech companies rebuilding demand generation for the post-inbound era. If you want to understand what that looks like for your specific market, [let's talk](/contact/).
