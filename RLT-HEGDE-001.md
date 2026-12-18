# RLT-HEGDE-001 — Reciprocal verification of self-attention complexity

**Status:** Proposed / preregistered; no RLT build, replay, or author endorsement yet.  
**Registered:** 2026-12-18.  
**Research objective:** Determine whether a bounded subset of the published mathematical claims, their Lean statements, and independently reproduced computational evidence correspond. Preserve distinctions between original claims, repairs, partial formalizations, and proof-step counterexamples.

## 1. Frozen intake

- Upstream: https://github.com/chinmayhegde/allpapers-lean
- RLT fork: https://github.com/thinkthoughts/allpapers-lean
- Baseline commit (upstream and fork heads matched at registration): `fd70120f31a702c349edf455fc3f5ebb7cb520f8`.
- First scope: `Attention/`, one of 21 separately buildable projects.
- Lean: `leanprover/lean4:v4.19.0`; Mathlib: `c44e0c8ee63ca166450922a373c7409c5d26b00b`. Preserve the complete upstream lockfile.
- Source: Duman Keles, Wijewardena and Hegde, *On the Computational Complexity of Self-Attention*, [arXiv](https://arxiv.org/abs/2209.04881), [ALT published version](https://proceedings.mlr.press/v201/duman-keles23a.html). Acquire both PDFs, record version and hashes, and distinguish numbering across editions. The upstream proof notes report one consulted PDF digest; verify the exact version before using it as an anchor.
- Upstream reported scope: six modules, 144 audited declarations, 14 source labels (4 direct, 10 partial). These are intake expectations, not independent RLT results. Declaration count includes generated helpers and must not be represented as a theorem count.

Intake references: [paper README](Attention/README.md), [statement map](Attention/Coverage.md), [proof notes](Attention/Papers/Attention/README.md), [inventory](Attention/Inventory.md), [audit source](Attention/scripts/Audit.lean), [build checker](Attention/scripts/check_paper.py).

## 2. Bounded mathematical obligations

| ID | Target | Required correspondence / challenge |
| --- | --- | --- |
| A01 | `Sliding.missed` | Compare the original Appendix B scheduling argument with the finite cardinality obstruction: at width 4m, there are at most 2mn visible pair slots versus k² = 4mn required pairs. Confirm counting assumptions and edition-specific source anchors. Failure of this proof step does not refute the complexity lower bound. |
| A02 | `Sliding.covers`, `Sliding.length_identity` | Independently enumerate the replacement schedule; verify all ordered pairs are covered and Lw = 8(qm)². Include edge cases and deliberately invalid schedules. |
| A03 | `Sliding.sliding`, `Sliding.rectangular` | Compare threshold/output definitions, mixed error assumptions and the q ≤ m budget against the published/repaired claim. Keep the finite reduction separate from SETH transfer, padding, bit cost, and unrestricted regimes. |
| A04 | `theorem5`, `corollary1`, `zero_mass` | Check the polynomial normalization domain and fixed-degree unit-cost real arithmetic model. Investigate the zero-row-sum witness at dot product −1 and degree 1. Do not infer uniform exponential approximation or finite-precision guarantees. |
| A05 | `Blocks.lemma6`, `Blocks.missing_factor` | Compare arXiv and proceedings Appendix F, determine which expression is corrected, and independently check the budget and counterexample. Do not attribute an arXiv-version error to the corrected proceedings. |

Names above are reading points, not validated source-to-declaration bindings. Resolve exact fully qualified names and source ranges at baseline. Check the original source independently rather than relying exclusively on the existing map.

## 3. Registered acceptance workflow

### 001A — Clean baseline and declaration audit

Use a fresh non-root workspace. Record OS, CPU/RAM, disk, tool versions, command exits, elapsed time and peak memory. Fetch dependencies only during preparation; use pinned dependencies for replay. Record any required downloads and verify the resulting lockfile is unchanged. Do not modify upstream proofs to make a baseline pass.

```bash
git clone https://github.com/thinkthoughts/allpapers-lean.git rlt-hegde-001-baseline
cd rlt-hegde-001-baseline
git checkout --detach fd70120f31a702c349edf455fc3f5ebb7cb520f8
git status --porcelain
cd Attention
lean --version
lake exe cache get
python3 scripts/check_paper.py
git status --porcelain
```

Require exact module-set reconciliation and count reconciliation. Independently enumerate declarations and audit transitive axiom dependencies, including relevant helpers. Reject extra axioms, sorry/admit and unaccounted modules; allowed dependency set is `propext`, `Classical.choice`, `Quot.sound`. Compare independent inventory with the upstream checker and investigate differences rather than silently adjusting counts.

### 001B — Independent mathematical checks

Write a standalone standard-library integer checker from the registered finite specifications, not a translation of the Lean proof tactics. Pre-register bounds (e.g. q,m from 1 through 10, with separate size cases for A01), expected pair sets and nonvacuous edge cases. Include exhaustive checks within the declared bounds and explicit failing mutations (e.g. omit a block, narrow visibility, alter the length identity). Demonstrate witnesses rather than simply asserting that a mutation fails. Independently test the polynomial denominator example. Report bounds and results; finite checks do not prove the universal statements.

For selected proof statements, register separately whether each altered assertion is (a) false with a checked counterexample, (b) provable but different in scope, or (c) unresolved. A failed proof attempt is not by itself a refutation.

### 001C — Reciprocal verification and replay

Freeze the source-to-statement map before reconciling independent findings with the upstream coverage classifications. Pin the RLT and RLT-RV revisions and checker/exporter versions in an evidence manifest; do not select a backend solely by availability. Evaluate a Lean 4.19.0-compatible independent checker (e.g. nanoda, if export compatibility is established). Record checked, rejected, unsupported and timed-out declarations individually; never count unsupported as PASS. Run a clean non-root replay with evidence hashes and a fail-closed report.

Keep distinct:
1. Source correspondence (including assumptions, quantifiers, conclusion, edition and scope).
2. Lean kernel verification and axiom dependencies.
3. Independent kernel replay.
4. Independent finite computational checks.
5. Author review of the registered correspondence.

## 4. Evidence and limits

Deliver a pinned manifest, command logs, inventory, axiom results, source map, negative-control results, independent finite-test record, second-checker coverage report, SHA-256 manifest and a concise RLT-RV reconciliation report. Use PASS / FAIL / UNSUPPORTED / TIMEOUT per executed check, with INCONCLUSIVE or NOT RUN for unresolved aggregate obligations as appropriate. A hash attests to artifact identity, not mathematical correctness.

No claim that the full paper, all 21 projects, or the SETH-dependent complexity lower bounds are certified follows from this experiment. The author has not yet endorsed this RLT plan.

After initial replay, invite Chinmay Hegde to review A01–A05 and the distinctions between original and repaired statements. If the collaboration is useful, extend the protocol to subsequent independent paper folders and explore reciprocal verification of Lea-generated artifacts.

RLT: https://github.com/thinkthoughts/rlt  
RLT-RV: https://github.com/thinkthoughts/rlt-rv  
Research: https://rlt-fro.now
