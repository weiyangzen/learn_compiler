# Research: sources/gcc/gcc/analyzer/constraint-manager.cc

## Purpose

`constraint-manager.cc` is the implementation of the analyzer's symbolic constraint domain. It evaluates comparisons, maintains equivalence classes, normalizes ordering relations, tracks bounded integer ranges, purges dead facts, merges path states, replays interprocedural summaries, and contains an extensive selftest suite that exercises the domain's semantics.

## Important APIs/Data Structures

- Constant/range helpers:
  - `compare_constants`
  - `can_plus_one_p`, `plus_one`
  - `can_minus_one_p`, `minus_one`
  - `bound::ensure_closed`
  - `range::{constrained_to_single_element, eval_condition, add_bound}`
- Bounded-range implementation:
  - `bounded_range` dumping, JSON export, containment, intersection, ordering
  - `bounded_ranges` canonicalization, validation, condition evaluation, hashing
  - `bounded_ranges_manager` interning plus union/intersection/inverse construction and switch-label conversion
- Equivalence and relation machinery:
  - `equiv_class` hashing, canonicalization, constant tracking, representative selection
  - `constraint` hashing, implication checks, dump/JSON rendering
  - `bounded_ranges_constraint` pointer-stable range attachment to an EC
- `constraint_manager` implements:
  - `add_constraint`
  - `add_unknown_constraint`
  - `add_constraint_internal`
  - `add_bounded_ranges`
  - `eval_condition`
  - `get_or_add_equiv_class`
  - `get_ec_bounds`
  - `purge`, `on_liveness_change`, `purge_state_involving`
  - `canonicalize`
  - `merge`, `for_each_fact`
  - `replay_call_summary`
  - `validate`

## Control Flow

Constraint insertion follows a layered refinement pipeline:

- `add_constraint(lhs, op, rhs)` first unwraps unmergeable wrappers and ignores values that cannot carry analyzer state.
- It checks whether the requested relation is already known true or false using `eval_condition`.
- It creates or looks up equivalence classes for both sides.
- For some `PLUS_EXPR` cases against constants, it derives a simpler implied constraint on the base symbolic value before adding the original relation.
- It delegates to `add_unknown_constraint` only after contradiction and redundancy checks pass.

`add_unknown_constraint` then normalizes by operator:

- `EQ_EXPR` merges equivalence classes, moves `svalue` members, transfers constant metadata, renumbers affected constraints and bounded-range attachments, and removes self-comparisons introduced by the merge.
- Non-equality comparisons reduce to internal `CONSTRAINT_NE`, `CONSTRAINT_LT`, or `CONSTRAINT_LE` forms and flow into `add_constraint_internal`.

`add_constraint_internal` performs three important tasks:

- enforces `param_analyzer_max_constraints`
- drops weaker existing constraints implied by the new one
- optionally performs transitive closure when `flag_analyzer_transitivity` is enabled

The transitivity path is the most behavior-rich logic in the file. It scans existing ordering constraints to:

- detect cycles like `a <= b` and `b <= a`, then collapse them into equality
- derive new orderings such as `a < c` from `a < b` and `b < c`
- infer exact equality from tight integer bounds such as `3 < x < 5`

Bounded-range insertion uses a parallel flow:

- singleton ranges are converted to equality constraints
- constants and constant-bearing equivalence classes are checked directly
- otherwise, existing EC-attached ranges are intersected; an empty intersection is infeasible, and a non-empty intersection tightens the stored range set

Queries split across three levels:

- direct self-comparison and constant-comparison fast paths
- EC-based reasoning through stored normalized constraints
- bounded-range and derived-bitmask reasoning, including `impossible_derived_conditions_p` for rejecting equalities inconsistent with known masked subexpressions

State cleanup is explicit:

- `purge` removes dead or targeted `svalue`s from equivalence classes
- deletes now-empty ECs
- removes or renumbers dependent constraints and bounded-range attachments
- drops purely constant constraints that no longer matter
- removes unreferenced constant-only ECs

Canonicalization is a separate pass used to maximize structural equality across states:

- sort members within each EC
- record original EC identities via representatives
- remove unused trivial ECs
- sort surviving ECs by representative
- remap all EC IDs inside constraints and bounded-range attachments
- sort constraints

Cross-state flow is fact-based:

- `for_each_fact` enumerates all explicit equalities, normalized constraints, and attached ranges in a source-independent form
- `merge` keeps only facts that are also true in another manager
- `replay_call_summary` maps summary facts back into caller-space via `call_summary_replay`

## Dependencies

- Core GCC folding and tree logic via `fold-const.h`, `tree-pretty-print.h`, and the tree comparison helpers.
- Analyzer infrastructure via `common.h`, `region-model.h`, `call-summary.h`, `analyzer-logging.h`, and `analyzer-selftests.h`.
- `region_model_manager` supplies canonical `svalue` instances and access to the shared `bounded_ranges_manager`.
- Selftest macros and helper builders from `analyzer-selftests.h` are heavily used in the checking-only test section.

## Integration Points

- Region-model execution calls into this file whenever control-flow conditions or symbolic assignments refine path feasibility.
- Bounded-range support integrates switch-case reasoning through `make_case_label_ranges`.
- Interprocedural analysis integrates through `merge` and `replay_call_summary`.
- Diagnostics and debugging integrate through pretty-printer dumps, JSON serialization, and text-art widget builders.
- Analyzer configuration integrates through `param_analyzer_max_constraints`, `flag_analyzer_transitivity`, `ENABLE_ANALYZER`, and `CHECKING_P`.

## Risks

- EC merging and deletion rely on meticulous renumbering. Miss one update site and the manager corrupts its internal references.
- The domain mixes three representations of knowledge: EC equality, normalized pairwise constraints, and bounded ranges. Keeping them consistent is nontrivial, and the file explicitly notes some places where range facts are not yet fed back into all query paths.
- `get_equiv_class_by_svalue` is linear over ECs and members, which is simple but can become expensive under large path states.
- Transitivity can recursively add more facts and trigger EC mergers mid-iteration. The implementation compensates with representative refreshes, but this is an inherently delicate area.
- Some logic is intentionally approximate. For example, bounded ranges are only used in selected evaluation/update paths, and complexity of symbolic derivations is managed conservatively rather than exhaustively.
- Pointer equality for consolidated `bounded_ranges` is correct only if all instances originate from the owning manager.

## Test/Build Signals

- This file has the strongest test signal of the five requested files. Under `CHECKING_P`, it includes dedicated selftests for:
  - scalar range updates
  - equality and ordering semantics
  - transitivity and cycle collapse
  - constant-driven implications
  - bounded-range construction, union, intersection, inverse, and dumping
  - purge behavior
  - bitmask-derived contradiction reasoning
- `analyzer_constraint_manager_cc_tests()` runs the suite twice, once with transitivity enabled and once disabled, which is a strong hint that both configurations are supported and expected.
- `validate()` adds internal invariant checking in checking builds, while release builds skip that cost.
- The whole implementation is gated by `ENABLE_ANALYZER`, so analyzer-disabled builds exclude both runtime logic and selftests from this unit.
