# Research: sources/gcc/gcc/ipa-predicate.cc

## Purpose
This source implements the operations behind GCC IPA predicates: compact logical conditions attached to inline summaries and other IPA reasoning so the compiler can express “this optimization fact holds when these call-context conditions are true.” The implementation supports conjunction/disjunction, evaluation against known truths, probability estimation, remapping across duplication/inlining, diagnostics, and LTO serialization.

## Important APIs/data structures
- `expr_eval_ops_equal_p`: compares symbolic parameter-transformation chains (`expr_eval_ops`) for structural equivalence.
- `ipa_predicate::add_clause`: inserts a clause into the bounded CNF/DNF-like representation while removing redundancy and recognizing obviously-true disjunctions.
- Boolean combinators: `ipa_predicate::operator&=`, `ipa_predicate::or_with`.
- Query operations: `evaluate`, `probability`, `dump`, `debug`, `operator==`/`!=`.
- Context remapping: `remap_after_duplication`, `remap_after_inlining`.
- Streaming: `stream_in`, `stream_out`.
- Formatting/helper functions: `dump_condition`, `dump_clause`.
- Condition creation: `add_condition`, which interns a new `condition` into an `ipa_fn_summary` unless an equivalent one already exists.

## Control flow
Predicate updates revolve around clause manipulation. `add_clause` first handles trivial true/false cases, then scans existing clauses to detect implication relationships in both directions: if an existing clause already implies the new one, insertion is skipped; if the new clause implies an old one, the old one is removed. When condition metadata is available, it also checks for mutually exclusive comparisons like `op == 5 || op != 5` and collapses such clauses to “obviously true” by dropping them. Clause capacity is fixed, so overflow degrades conservatively toward “more true” by refusing to add extra precision.

Evaluation is straightforward: `evaluate` returns false as soon as some clause has no overlap with `possible_truths`; otherwise it succeeds. `probability` uses the same clause scan but computes an approximate truth probability based mainly on `changed` conditions and `inline_param_summary.change_prob`, returning conservative full probability when detail is unavailable.

The remapping flows are where the file integrates with IPA transforms. `remap_after_duplication` masks clauses by truths that remain possible in the duplicate. `remap_after_inlining` translates each callee-side condition into caller-side parameter numbering and aggregate offsets, recreates compatible caller conditions with `add_condition`, ORs the remapped alternatives inside each clause, then ANDs the resulting clause predicates together and with the callee’s top-level execution predicate.

## Dependencies
- IPA summary structures: `ipa_fn_summary`, `ipa_node_params`, `ipa-cp`, `ipa-prop`, `ipa-fnsummary`.
- GCC tree/value infrastructure: `tree`, `tree_code`, VRP equality helpers, type compatibility tests, folding/comparison inversion helpers, generic tree printing.
- Streaming/LTO infrastructure via `data-streamer.h`.
- Probability/profile helpers such as `REG_BR_PROB_BASE`.

## Integration points
- Condition storage lives in `ipa_fn_summary->conds`, and `add_condition` marks parameters as used by IPA predicates through `ipa_set_param_used_by_ipa_predicates`.
- Inlining and cloning passes consume `remap_after_inlining` and `remap_after_duplication` to preserve predicate meaning after callgraph transforms.
- Dump/diagnostic support feeds GCC dump files for explainability of inline-summary decisions.
- Predicate serialization allows summary information to survive LTO partitioning.

## Risks
- The representation is intentionally bounded (`max_clauses` and 32 condition bits). Precision is sacrificed silently once limits are hit, so consumers must tolerate conservative “maybe true” answers.
- `remap_after_inlining` drops precision when operand maps are missing, offsets are incompatible, or by-reference aggregate conditions cannot be preserved. That is safe but may suppress profitable specialization.
- Equality and contradiction detection depends on structural comparison of value trees and symbolic parameter ops; subtle mismatches can prevent deduplication and waste clause capacity.
- Probability estimation mostly understands `changed` conditions; other condition kinds default to full probability, so the metric is approximate rather than general.

## Test/build signals
- Build-time signal is successful compilation against `ipa-predicate.h` and the IPA summary APIs.
- Regression tests should cover clause simplification, contradiction detection, bounded-clause fallback, remapping across inlining/duplication, and LTO stream round-trips.
- Dump-based tests are especially useful because `dump_condition` and `dump` expose the logical structure and help confirm that predicate remapping preserved meaning.
