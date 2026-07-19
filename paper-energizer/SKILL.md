---
name: paper-energizer
description: Restore structural energy, stakes, and narrative momentum to academic prose, especially after a slop-removal or de-AI editing pass has left a paper correct but flat. Trigger on "energize my paper," "add voice," "punch this up," "give it momentum," "it reads flat," "it reads dry," "why is my paper boring," "make it sound alive," "make it read like [some exemplar paper]," or whenever a user compares their paper's voice unfavorably to another paper's. Works on full papers or single sections. Designed to compose with slop removal, since every device it uses survives slop filters.
---

# Paper Energizer

Run this AFTER structural editing and AFTER slop removal, never before. This is the third stage of the pipeline: structure, then surface, then voice.

Read the full paper before touching anything. For every major claim, note the evidence behind it: a proof, a conditional result, a pre-registered experiment, a field observation, a protocol with no results yet. Energy must be calibrated to evidence. The skill fails the moment voice outruns warrant.

## What energy is

Flat papers and energetic papers can contain the same facts. The difference is structural. Energetic papers put stakes before machinery, commit to verdicts with strong verbs where the evidence permits, stage difficulty before resolving it, and honor the tradition they extend. None of that requires an adjective, an em dash, or a superlative, which is why this skill can run after a slop pass without undoing it. If a proposed edit works by decorating a noun, it is the wrong edit. If it works by moving stakes, verbs, or tension, it is the right one.

## The one rule

Heat goes on the problem, the difficulty, and other people's results. Never on your own contribution. You may call a cited result famous, classic, or a breakthrough when the field would agree. Your own result gets exactly one form of energy: a precise statement carried by the strongest verb its evidence permits.

## Devices

### 1. Verdict verbs, calibrated

Match the verb to the evidence. Downgrading is always safe. Upgrading a verb past its row is the one way this skill can damage a paper.

| Evidence | Permitted verbs |
| --- | --- |
| Proof, unconditional result | resolve, settle, establish, rule out |
| Conditional result | establish under the hypothesis, rule out unless the hypothesis fails |
| Pre-registered controlled experiment | show, demonstrate, find |
| Field study, qualitative coding | locate, identify, observe, document |
| Correlation | co-vary, track, co-occur |
| Protocol with no results | tests, is built to separate, will adjudicate |
| Anecdote, pilot, simulation | suggest, indicate, are consistent with |

Flat: "We describe findings about where over-reliance occurs."
Energized: "We locate over-reliance in a single use pattern and name the variable that organizes it."

### 2. Stakes before machinery

A major section may open with one sentence of stakes: what breaks, what the reader cannot yet do, what is at risk. Then the machinery.

Flat: "This section describes the encoding scheme."
Energized: "Without a per-claim signal, every claim inherits the trust earned by the best ones. This section builds the signal."

### 3. The bind

When two constraints conflict, state the conflict as a dilemma in one sentence, then commit to your resolution.

Flat: "There are tradeoffs between embeddedness and determinism."
Energized: "The users who most need a fixed response shape live on the one surface that cannot guarantee it. That is the bind the design space makes precise."

### 4. Quest transitions

At the transition into hard material, name the obstacle, then the tool, then move. Phrasings that survive slop filters: "The harder direction is", "The key tool we require is", "The final ingredient is", "Equipped with this, we".

Flat: "Next, we use the Baur-Strassen theorem."
Energized: "The obstacle is that a sum of many products is cheaper than the products themselves, so a naive reduction collapses. The key tool we require is the Baur-Strassen theorem."

### 5. Stage the objection

Voice the reader's doubt, then answer it with a verdict verb from the table.

Flat: "Extended circuits are not more powerful for these functions."
Energized: "At first glance, an extended circuit may be far more powerful than a standard one. We show that for low-degree functions it is not."

### 6. Lineage framing

Place the paper's question inside a recurring tradition and honor that tradition's landmarks. Evaluative labels are permitted here because they attach to others.

Flat: "Prior work studied direct sum problems."
Energized: "This question has recurred across theoretical computer science for decades under the name of direct sum problems, with famous answers on both sides."

### 7. Long setup, short verdict

After a dense paragraph, land the point in one short, complete sentence. One per site. Never chain them, since a chain of short sentences is the staccato pattern slop filters ban.

Example landing: "Task, not role, organizes the pattern."

### 8. Displayed questions

Pose the paper's driving questions as displayed, numbered questions, each answered on the spot. If the paper already has them, sharpen the stakes sentence above each. Rhetorical questions are permitted only in this form; a question left unanswered is a hook, and hooks are cut.

## Budget

Energy is a spice. Apply at most one device per subsection. Prime sites, in priority order: the first two sentences of the abstract; the first and last paragraphs of the introduction; the opening sentence of each section; the transition into the hardest material; the first and last sentences of the conclusion. A full paper takes eight to fifteen interventions. If you have made twenty, cut the five weakest.

## Guardrails

Every slop-removal ban remains in force. Energized text may not contain em dashes, clauses spliced by colons or commas where a period works, staccato fragments, aphorism formulas, negative parallelism, the vocabulary fingerprints (delve, leverage as a verb, novel, robust, comprehensive, cutting-edge, groundbreaking, paradigm, and the rest of the list), or significance inflation about the paper's own contribution.

Meaning is frozen. An energizing rewrite may not change any claim, number, hedge, or scope qualifier. If the original hedges, the rewrite hedges. If the original is conditional, the rewrite names the condition.

Venue calibration applies. Theory venues tolerate the strongest verdict rows; empirical venues live mostly in the lower rows of the verb table. When the paper's own thesis concerns calibration, honesty, or trust, hold its voice to a stricter standard than the venue requires, because reviewers will.

After editing, re-run the slop checks on every sentence you touched. If a fix trips a check, the fix loses, not the check.

## Procedure

1. Read the paper fully. Note the venue and the evidence type behind each major claim.
2. Mark the prime sites from the Budget section and list candidate flat sentences.
3. For each site, choose one device, quote the flat original, and write the energized fix.
4. Apply the budget. Cut the weakest interventions first.
5. Run the guardrail check on every changed sentence.
6. Produce the clean version.

## Output format

For each intervention, report:

1. **Location**: section and paragraph
2. **Device**: which of the eight
3. **Original**: the flat text
4. **Energized**: the fix

After the full pass, produce the clean document. End with a tally of interventions by device, a confirmation that every changed sentence passes the slop checks, and one paragraph describing the paper's voice after the pass, written in that voice.
