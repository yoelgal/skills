---
name: design-doc-writing
description: >-
  Write or review a design doc for work that spans several pull requests, several systems, or a system someone else
  owns, and get it reviewed by each system's owner before the build starts. Use when you plan a feature, write an HLD
  or an implementation plan, or are asked to share a technical plan. Trigger phrases: design doc, HLD, implementation
  plan, technical plan, write up the plan, share the plan.
---

# Design doc writing

A design doc is a proposal that the owners of the affected systems can change while changing it is cheap. Write it
before the build. A doc written after the code is a report: the reader's corrections now cost rework, and they know it.

Read [references/writing-rules.md](references/writing-rules.md) before you write. It sets the voice and the
plain-words rules. Its length budgets do not apply here: size the doc to the decisions it asks for.

## When a doc comes first

Write the doc, and wait for its review, before any code when one of these is true:

- The work needs more than one pull request.
- It touches a system, a service or a data store that another person or team owns.
- It adds a new place where data is stored, moved or shown.

A one-file change with an obvious approach needs no doc.

## Before you write

Do these three first. Each one changes the design, so each one comes before the outline.

1. **Find the owner of every system the work touches, and learn where that system is going.** Look first: its docs,
   its roadmap, recent pull requests, the team's channel. Then ask the owner what the tools could not answer: what is
   being replaced, what is being moved, where new code of this kind belongs. A design that fits the system as it is
   today can be wrong for the system as it will be next month.
2. **Check every fact at its source, today.** Fetch each repository before you read it. Re-read what the requester
   told you, and treat anything they said that your reading contradicts as a reason to check again. Write down where
   and when each load-bearing fact was checked.
3. **Cut the work into pull requests before you design the code.** Each one is a change a reviewer can judge alone.
   Use the reviewer's size limit if they have one. Without one, plan for about 500 changed lines that a person has to
   read, not counting generated files and fixtures. A piece that will not fit is two pieces.

## Structure

```markdown
# <What changes, for whom>

<Lead: what you propose, what you need from the reader, and by when. State what is built and what is proposed.>

## Background
<What exists today, and what is wrong with it for the user. Only what the design depends on.>

## Design
<A diagram, then the steps. See "The diagram" below.>

## Where it lives
<Which repository and service holds each new part, and why there, given where each system is going.>

## Who sees what
<For each consumer: the data it receives, the least it needs, and what stops it getting more.>

## Decisions
<A table: decision, what we propose, the alternative, the reason.>

## Pull requests
<A table in merge order: what each does, its size, its reviewer, what it waits for.>

## Risks
<A table: risk, its size as a number, what we do about it.>

## Rollout
<Numbered steps, with the flag and who signs off.>

## Open questions
<A table: question, what the spec says, what we recommend and why, owner, what it blocks.>
```

Leave out a section with nothing in it.

## The diagram

Draw one whenever more than two deployable parts talk to each other. Prose makes the reader build the picture
themselves, and they build a different one.

- One box per deployable part: an app, a service, a job, a queue, a store. Never one box for a family of services.
- Label every arrow with what crosses it and who starts the call.
- Mark where data comes to rest, and each line where trust changes: the browser to a server, one account to another.
- Show which side produces each file or record. A reader who cannot tell assumes the unsafe side.

## Rules

- **Name the part, not the family.** "The ledger" is several services. Write the service, the endpoint and the store.
  Plain words explain a name. They never replace it.
- **Give the reason that is true.** For each decision, state the alternative. If your reason is just as true of the
  alternative, it is not the reason. A reason that falls to one "so what?" gets rewritten or the decision gets
  reopened.
- **Start from the least each consumer needs.** Every field shown to a user or passed to another service is listed
  with why that consumer needs it. More fields need a reason. Fewer do not.
- **Ask the person who owns the answer.** Before a question goes in the table, look up what the spec or the ticket
  already says, and write it beside the question. Give your recommendation and its reason. A question the spec
  answers is not open.
- **Say what is built and what is proposed.** If code exists, say so in the lead, and say what it would cost to
  change. Never present finished work as an open choice.
- **Simplify the sentences, keep the facts.** A readability pass may shorten sentences and swap long words. It may
  not remove a component name, a number, a boundary or a condition.

## Before you share it

1. Give the doc to a fresh agent with no context from you, in the role of the strictest owner of the systems it
   touches. It asks of every step: from where, to where, who is trusted, why here, why this much data, what happens
   when this moves. Fix what it cannot answer from the page.
2. Have a second fresh agent check every factual sentence against its source.
3. Share it where the team reviews designs, and ask the owner of each touched system by name.
4. Start the build when the owners have answered, or when the user says to go ahead on the open points.

## After review

Answer every comment in the doc, where it was left. Change the doc to match each decision, so it stays the one
description of the design. A comment that changes where the work lives, or how it is split, stops the build until it
is settled.

## Gotchas

- A local clone can be weeks old. A conclusion drawn from it, such as "the service cannot do this", may already be
  false.
- The owner's largest corrections are usually about direction: where code belongs and what is about to be replaced.
  No amount of reading the current code reveals them.
- A reviewer who has to ask "from where?" has found a missing name, not a missing explanation.
