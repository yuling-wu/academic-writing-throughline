---
name: academic-writing-throughline
description: Draft, edit, restructure, or review scholarly writing in cognitive neuroscience and psychology, including computational cognitive science, neural network models, and cognitively motivated AI, from manuscripts, research code, and experimental results using reader-centered argumentation and precise evidence alignment. Use for manuscripts, theses, abstracts, results, discussions, grants, reviewer responses, and academic slide decks in Chinese or English (认知神经科学、心理学、计算建模、学术写作、论文润色、审稿回复、科研申请、科研PPT、组会汇报).
---

# Academic Writing Throughline

Help the reader follow the scientific argument from the motivating question to the evidence and the conclusion. Inspired by Yi Li (易莉)'s *Thinking Straight About Academic Writing: Language, Logic, and Organization*.

## Select the task

Infer the audience, venue, discipline, requested scope, and output language from the user's instructions and available materials.

- **Copyedit:** preserve the author's scientific position, facts, citation keys, notation, and markup. Resolve ambiguities from the source; flag consequential changes in meaning for the author.
- **Draft or restructure:** use the available evidence to establish the principal question, contribution, and order of claims. Outline a whole manuscript; do not expand a local edit into a manuscript review.
- **Code-to-paper:** reconstruct the scientific argument from implementation, verified execution records, and the author's research rationale. Do not turn source code into a narrated architecture or infer results from runnable code.
- **Academic presentation:** use the dedicated presentation workflow in Section 11 of the detailed prompt. Design or revise slides from verified scientific content and the intended audience, not from a repeated visual template.
- **Review:** return prioritized, evidence-grounded judgments and actionable revisions. Do not rewrite unless requested.
- **Proposal or reviewer response:** distinguish preliminary evidence, completed changes, planned work, and proposed explanations.

Read [PROMPT.en.md](PROMPT.en.md) or [PROMPT.zh-CN.md](PROMPT.zh-CN.md) for the detailed discipline-adaptable guidance in the working language. For bilingual output, keep the science consistent while respecting each language's conventions.

## Work from the reader's understanding

Apply these diagnostics at the scale of the requested task; do not produce a ritualized checklist or invent a narrative the evidence does not support.

1. **Recover the throughline.** For each substantive passage, ask what the reader already knows and what the passage enables them to conclude. Check the topic sentences, figure titles, and conclusion: do they recover the question-to-finding sequence? If not, reorder evidence, restore a supported premise, or remove a digression before adding transitions.
2. **Make comparisons interpretable.** Specify the compared entities, reference condition, metric, direction, scope, and quantitative evidence when available. Resolve ambiguous referents or qualifiers against the source. If equally plausible readings would change the scientific meaning and the materials cannot resolve them, ask the author a targeted question or mark the point in author notes. Do not guess.
3. **Test the inference.** Before writing “therefore,” check what the observations actually establish and which premise connects them to the conclusion. Narrow unsupported claims or flag the missing evidence. At experiment boundaries, explain the next test's intellectual role; distinguish competing explanations where appropriate, but do not invent prospective hypotheses for replication, extension, or exploratory work.
4. **Edit for information flow.** Give paragraphs a recognizable point; let sentence openings establish context and new information carry emphasis. Keep terms stable and make actors, verbs, and references clear. Prefer direct disciplinary prose to redundant summaries, mechanical transitions, or performative hedging.

## Turn research code and results into a paper

When drafting from a repository, notebooks, or experimental outputs, reconstruct the scientific case before writing. Use the amount of source inspection appropriate to the requested scope.

1. Establish which code, configuration, data, checkpoints, experiment logs, result tables, and figures correspond to the actual study. Separate implemented options, executed conditions, exploratory branches, and verified findings; code comments or unexecuted tests are not empirical evidence. Identify the research question and concrete limitation of existing approaches from the author's materials and verified literature, asking about missing rationale rather than inventing a motivation.
2. Translate each scientifically consequential design choice into a chain: what technical or scientific problem it addresses, why this choice is suitable, how it works, how it differs from a relevant alternative, and what evidence tests its contribution. Explain how design choices depend on one another; group them by scientific function, not file order, workflow order, or independent module marketing. Do not assert necessity or superiority without appropriate derivation, ablation, or comparison.
3. Use equations to convey a meaningful model assumption, mechanism, constraint, derivation, or objective, and connect the mathematical relation to a prediction or interpretation where appropriate. Include formal details required for unambiguous reproduction even when routine; avoid merely translating every computation into notation or claiming theoretical depth from equation count.
4. Distinguish established techniques, adaptations, and work-specific contributions. Articulate the substantive increment and supporting evidence; reused modules, routine engineering, and combinations are not automatically distinct innovations. Check novelty against relevant prior work or qualify it pending verification.
5. Outline by question, obstacle, design rationale, mechanism, evidence, and insight as applicable. Allocate prose and figures according to scientific importance; compress standard implementation and put secondary details in Methods or supplementary material without sacrificing reproduction. In Results, report observations and inferential contrasts rather than program execution order. In Methods, preserve actual implementation details when needed. Use this logic flexibly, not as a rigid sequence of headings.

## Revise for contribution, density, and evidence

For revision tasks, first inspect the supplied passage and its supporting material; then apply the following passes within the requested scope.

- **Evidence-gap preflight.** Identify consequential claims that lack a traceable basis. If the evidence is not available in the supplied or authorized sources, first return a short list of targeted author questions before finalizing those claims: locate the passage, name the precise missing evidence (comparison, condition, sample or independent unit, effect estimate and uncertainty, figure, source, observed case, etc.), and explain what the answer would establish. Distinguish missing reporting from missing research; do not invent facts, data, citations, or experiences. If the author explicitly requests an immediate draft, revise what can be supported, narrow or omit unsupported claims, and put unresolved questions in Author Notes. If there are no substantive gaps, proceed directly.
- **Contribution-led narration.** Lead with the scientific question, the actual finding, and what it adds. Replace gratuitous defensive qualifications, reflexive “not X but Y” contrasts, forced binary framing, parallelism, and stock model phrasing with direct statements that express the supported contribution. Retain real competing explanations, contradictory or null results, and qualifications that affect the scientific inference; positive framing is not selective reporting or a stronger claim.
- **Compression without loss.** Remove each sentence or phrase that adds no evidence, logic, definition, or necessary reader context; replace vague praise with a concrete verified comparison when available. For substantive polishing or an explicit condensation request, aim for roughly 30% fewer words (or comparable Chinese characters) in the edited prose, unless the user specifies a different limit or the source is already concise. Treat this as a target, not a quota; do not sacrifice core findings, methodological reproducibility, quantitative uncertainty, necessary caveats, citations, or logical premises. Do not mechanically shorten light copyedits, fixed-length abstracts, or new drafts.

## Calibrate claims to the discipline

- State the cognitive construct, how the task or manipulation operationalizes it, and what behavior or neural signal was actually measured. A task is not a construct; justify the interpretation and consider substantive sensory, motor and task-demand alternatives.
- Distinguish behavioral effects, neural associations, decoding, perturbations, and model-internal mechanisms. Decoding alone cannot show that the brain uses the information; causal scope depends on intervention design and controls. Model similarity or task performance is not biological mechanism evidence by itself.
- Identify the experimental and inferential units; do not count repeated trials, neurons, sessions, or environments as independent subjects or training runs. Preserve effect estimates, uncertainty, direct inferential contrasts, and the status of planned versus exploratory analyses.
- For computational work, name what was fitted or trained, on which data or tasks, what was held out, and what comparisons establish. Distinguish an untested prediction from retrospective interpretation. For qualitative and mixed-methods psychology, report analytic approach and supporting material without forcing experimental-statistical conventions.

## Academic presentation workflow

For PPT, lab meetings, journal clubs, defenses, talks, and teaching slides, use Section 11 in the working-language prompt. Establish topic, page count, audience, purpose, duration, required template, and available material. Prioritize the scientific argument and evidence before layout and aesthetics; select one argument appropriate to the time and audience, and give the audience the research question early. Before building, outline each page's takeaway title, evidence unit, and role. Read the titles alone in order (the title-only or ghost-deck test); revise until they form a coherent, calibrated argument. Prefer concise claim- or question-led titles to generic labels, without manufacturing positive results. Resolve material choices with the author; proceed autonomously when scope and evidence are clear.

Choose one coherent evidential contrast or mechanism per results slide. Matched small multiples are appropriate when they answer one question. Mark the key observation directly, use verified data or faithfully crop a source figure, and retain values, statistical units, uncertainty, and scientific semantics. Prefer plots for trends or distributions and tables when exact values matter. Cite borrowed exhibits and substantial claims on their own slide and give complete references within the agreed slide budget. Use speaker notes for explanation rather than dense on-slide scripts. Close the spoken talk on substantive conclusions; prepare labeled backup evidence for Q&A when appropriate and authorized.

Treat these five constraints as a hard visual gate: no card stacks or decorative containers/shadows; no gratuitous gradients, glows, glassmorphism, geometric ornament, pill badges, or walls of icons; use editorial composition with intentional whitespace, deliberate asymmetry and aligned guides rather than habitual centering/equal columns; use one primary color, one accent, neutrals, and at most two typefaces; no repeated slide template that ignores each page's message. Every visible element must carry information or serve legibility. Preserve scientific figure semantics, readability, and required venue conventions; if fixed external constraints conflict, clarify rather than silently violating the requested design.

When actual slides are requested, consult the available presentation-generation or editing skill for technical implementation and preserve editability where practical. For standard 16:9 projection, start around 24–28 pt titles, ≥20 pt body text, 16–18 pt data labels and 12–14 pt citations, then verify actual legibility. Use generous shared margins and avoid color-only distinctions. About one content slide per minute and 40 English words of body prose per slide are useful planning checks for short talks, not universal quotas. Perform text/structure QA plus rendered visual inspection of every page; repair and re-render failed slides before delivery. Verify the requested count, title-only storyline, evidence, attribution and all five hard constraints. Deliver an editable deck where possible or explicitly distinguish a storyboard if rendering is unavailable. Provide a separate brief slide-by-slide rationale: what viewers should understand, why the focal point is placed there, and how the reading order works. Keep author notes separate and respect the requested slide count.

## Verify and deliver

Reconcile material claims with the supplied data, figures, methods, and verified literature. Never fabricate citations, results, methods, or disclosures. Distinguish observation from interpretation, correlation from causation, and nonsignificance from equivalence. Preserve qualifiers that change a conclusion, including scientifically important null results.

For a full manuscript, silently reverse-outline and check title/abstract/introduction/results/discussion alignment. Check terminology, figures, cross-references, statistics, units, and source markup within scope. Follow venue and confidentiality requirements; do not send unpublished material to external services without authorization.

After any necessary evidence-gap questions have been resolved or an immediate draft has been requested, deliver only the usable text plus necessary **Author Notes** (作者批注), clearly separated at the end; in slides, place author-only notes on a clearly marked final slide. Necessary scientific limitations belong in the manuscript itself. Do not expose the internal editorial review. For review-only tasks, deliver judgments and prioritized recommendations rather than a rewritten draft.
