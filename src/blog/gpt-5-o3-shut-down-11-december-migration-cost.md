---
title: GPT-5 and o3 Shut Down 11 Dec: Cost to Move
description: OpenAI removes gpt-5, gpt-5-mini, gpt-5-nano, o3 and the Pro models from its API on 11 December 2026. See what the replacements cost and how to move.
date: 2026-11-29
image: /assets/blog/gpt-5-o3-shut-down-11-december-migration-cost-hero.jpg
imageAlt: A calendar page marked 11 December beside two price tags for an old and a new model
tools: deadline-checker, prompt-cost-compare, prompt-diff, cost-forecaster, model-prices
related: ai-api-deadlines-30-november-checklist, gpt-5-6-sol-promo-price-ends-30-november, how-to-test-a-prompt-change-before-shipping
guide: no
---
OpenAI's deprecations page says six of its API models stop accepting requests on 11 December 2026: gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3 and o3-pro. The replacements OpenAI names are not cheaper for most of them. At list prices, moving gpt-5 to GPT-6.1 Sol costs about 20% more for the same token volume, and moving gpt-5-mini to GPT-6.1 Terra costs three times as much. This guide lists what is shutting down, what each move costs, and how to switch without an outage.

[[toc]]

## What OpenAI says

OpenAI's deprecations page, as we read it on 29 November 2026, lists these shutdowns with a notice date of 11 June 2026:

| Shutdown date | Model | Recommended replacement |
|---|---|---|
| 11 Dec 2026 | `gpt-5` (`gpt-5-2025-08-07`) | `gpt-6.1-sol` |
| 11 Dec 2026 | `gpt-5-mini` (`gpt-5-mini-2025-08-07`) | `gpt-6.1-terra` |
| 11 Dec 2026 | `gpt-5-nano` (`gpt-5-nano-2025-08-07`) | `gpt-6-luna` |
| 11 Dec 2026 | `gpt-5-pro` (`gpt-5-pro-2025-10-06`) | `gpt-6.1-sol` with `reasoning.mode: pro` in the Responses API |
| 11 Dec 2026 | `o3` (`o3-2025-04-16`) | `gpt-6.1-sol` |
| 11 Dec 2026 | `o3-pro` (`o3-pro-2025-06-10`) | `gpt-6.1-sol` with `reasoning.mode: pro` in the Responses API |

The page also says: "Fine-tuned versions of the models listed above follow the same shutdown schedule as their underlying base models." Its general definitions say a deprecated model can be used until its shutdown date, and after that it "no longer accepts requests through the standard API."

One caution. Other copies of this page and several third-party sites name different replacements, such as GPT-5.6 Sol or GPT-5.5. The recommended targets appear to have been updated since the June notice, so read the live page before you choose.

## What the move costs

These are list prices per million tokens. The old prices come from OpenAI's model and pricing pages, and the new ones from OpenAI's pricing and model pages.

| Model | Input | Cached input | Output |
|---|---|---|---|
| gpt-5 | $1.25 | $0.125 | $10.00 |
| o3 | $2.00 | $0.50 | $8.00 |
| gpt-5-mini | $0.25 | $0.025 | $2.00 |
| gpt-5-nano | $0.05 | $0.005 | $0.40 |
| GPT-6.1 Sol | $2.00 | $0.10 | $10.00 |
| GPT-6.1 Terra | $1.00 | $0.05 | $5.00 |
| GPT-6 Luna | $0.10 | $0.01 | $0.50 |

The GPT-6.1 Sol price is the one we read on OpenAI's model page on 25 November, and we did not recheck it today. We leave the two Pro models out of the table. Our price catalogue lists o3-pro and gpt-5-pro, but we found no published price for the Pro reasoning mode, so a Pro comparison would be a guess.

## A worked example

Take a workload of 20 million input tokens and 5 million output tokens a month. This is an illustration, not a typical figure. Use your own numbers.

| Move | Before | After | Change |
|---|---|---|---|
| gpt-5 to GPT-6.1 Sol | $75 | $90 | +$15 a month (+20%) |
| o3 to GPT-6.1 Sol | $80 | $90 | +$10 a month (+12.5%) |
| gpt-5-mini to GPT-6.1 Terra | $15 | $45 | +$30 a month (3 times) |
| gpt-5-nano to GPT-6 Luna | $3 | $4.50 | +$1.50 a month (+50%) |

For example, gpt-5 is 20 x $1.25 + 5 x $10 = $75, and GPT-6.1 Sol is 20 x $2 + 5 x $10 = $90. Over a year, the gpt-5 move adds $180 and the gpt-5-mini move adds $360 at these volumes.

Two limits on this arithmetic. It is a price per token, not a price per task. A different model can write longer or shorter answers, and reasoning models bill their thinking as output tokens, so your real bill can move either way. Measure it on your own prompts, as described below. Second, the gpt-5-mini row is not the only option. GPT-6 Luna costs $0.10 and $0.50, which would make the same workload $4.50. OpenAI does not name Luna as the replacement for gpt-5-mini, so treat it as something to test, not a recommendation.

You can run your own volumes in the [Cost Forecaster](tool:cost-forecaster) and compare the models side by side in [Prompt Cost Compare](tool:prompt-cost-compare).

## How to move before 11 December

1. **Find every use.** Search your code, configuration and any no-code tools for `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro`, including dated snapshot names. Check for fine-tuned models too, because they follow the same date.
2. **Pick a target and a cheaper alternative.** Start with OpenAI's named replacement. For high-volume, simple tasks, also test the next tier down. The [Model Picker](tool:model-picker) helps you shortlist.
3. **Test on real prompts.** Run 50 of your own prompts on the old and new model. Compare quality, output length and any tool calls. The [Prompt Diff](tool:prompt-diff) tool shows what changed between two prompts, and [how to test a prompt change before shipping](post:how-to-test-a-prompt-change-before-shipping) gives a routine.
4. **Count output, not only input.** Output tokens cost more than input tokens, and thinking counts as output on reasoning models. See [input vs output tokens](post:input-vs-output-tokens-why-output-costs-more) and use the [Token Counter](tool:token-counter) on the answers you get back.
5. **Use caching.** Cached input is a fraction of the input price on both the old and new models. See [prompt caching and batch discounts](post:prompt-caching-and-batch-discounts-explained).
6. **Keep a fallback.** After 11 December a request to a removed model fails. If your code treats that as a fatal error, your feature goes down. See [how to choose a backup LLM](post:choose-a-backup-llm-for-outages) and estimate the cost with the [Failover Cost Estimator](tool:failover-cost-estimator).
7. **Ship early.** Finish a few days before the date, so there is time to roll back a bad prompt change. Add the date to the [Deadline Checker](tool:deadline-checker) if you track several.

GPT-6.1 Sol's price context matters too. Its older sibling, GPT-5.6 Sol, has a promotional price that ends on 30 November. See [GPT-5.6 Sol promo price ends 30 November](post:gpt-5-6-sol-promo-price-ends-30-november), and the [30 November checklist](post:ai-api-deadlines-30-november-checklist) for the other deadlines that week.

## Frequently asked questions

### When do GPT-5 and o3 stop working in the API?

On 11 December 2026, according to OpenAI's deprecations page. The notice was published on 11 June 2026.

### Which models are affected?

gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3 and o3-pro, and their dated snapshots. Fine-tuned versions of these models follow the same date.

### Is the replacement cheaper?

Not for most. At list prices, GPT-6.1 Sol costs more than gpt-5 on input and the same as o3, with output at $10 against $8 for o3. GPT-6.1 Terra costs four times gpt-5-mini on input, and GPT-6 Luna costs twice gpt-5-nano on input. Your real cost depends on how many tokens each model uses for your tasks, so test before you switch.

### Is the replacement a drop-in swap?

Not necessarily. These are different models, with their own style, length and tool behaviour. Compare them on your own prompts first.

### Does this affect ChatGPT?

This guide covers the API only. OpenAI lists the retirement of models inside the ChatGPT app separately in its release notes.

### What if I use these models through Azure or another platform?

The date above is for OpenAI's own API. Other platforms publish their own retirement schedules, and we did not check them. Look at your platform's documentation.

## Sources

- [OpenAI: API deprecations](https://developers.openai.com/api/docs/deprecations) (GPT-5 and o3 shutdowns on 11 December 2026, replacements, fine-tuned models; read 29 November 2026)
- [OpenAI: API pricing](https://developers.openai.com/api/docs/pricing) (gpt-5, gpt-5-mini, gpt-5-nano and GPT-6.1 Terra prices)
- [OpenAI: o3 model page](https://developers.openai.com/api/docs/models/o3) (input $2.00, cached input $0.50, output $8.00)
- [OpenAI: GPT-5 model page](https://developers.openai.com/docs/models/gpt-5) (input $1.25, cached input $0.125, output $10.00)
- [OpenAI: GPT-6 Luna model page](https://developers.openai.com/api/docs/models/gpt-6-luna) (input $0.10, cached input $0.01, output $0.50)
- [OpenAI: GPT-6.1 Sol model page](https://developers.openai.com/api/docs/models/gpt-6.1-sol) (input $2.00, cached input $0.10, output $10.00; read 25 November 2026)
- Worked example: our own calculation from the prices above, with an illustrative workload.
