# Research: sources/gcc/gcc/analyzer/constraint-manager.h

## Purpose

`constraint-manager.h` declares the analyzer's path-sensitive constraint domain. It models equalities, inequalities, and bounded integer ranges between symbolic values by organizing values into equivalence classes and attaching relational facts to those classes. This is the core public contract for reasoning about feasible execution states.

## Important APIs/Data Structures

- `bound_kind` distinguishes lower versus upper endpoints.
- `bound` stores a constant endpoint and whether the endpoint is closed. `ensure_closed` and `get_relation_as_str` support normalization and presentation.
- `range` represents a possibly open-ended scalar interval and provides:
  - `constrained_to_single_element`
  - `eval_condition`
  - `below_lower_bound` / `above_upper_bound`
  - `add_bound`
- `bounded_range` is a closed integer interval with JSON/text-art dump support, containment testing, intersection, comparison, and singleton detection.
- `bounded_ranges` is a canonicalized set of `bounded_range` objects suitable for switch labels and sparse value sets. It carries hashing, JSON dump, tree-widget rendering, condition evaluation, and membership checks.
- `bounded_ranges_manager` owns and consolidates `bounded_ranges` instances so equal range sets can be pointer-compared after interning.
- `equiv_class` groups `svalue` instances known equal to one another and optionally tracks a representative constant.
- `constraint_op` is the normalized internal relation set: `!=`, `<`, and `<=`.
- `equiv_class_id` is an index wrapper used to refer to equivalence classes safely within constraints.
- `constraint` stores a relation between two equivalence classes and exposes printing, JSON conversion, hashing, equality, and implication checking.
- `fact_visitor` is the enumeration interface for exporting facts from a constraint manager.
- `bounded_ranges_constraint` ties one equivalence class to one consolidated `bounded_ranges` object.
- `constraint_manager` owns the full domain state:
  - equivalence classes
  - normalized relational constraints
  - bounded-range constraints
  - mutation, query, purge, merge, replay, canonicalization, and validation APIs

## Control Flow

The header defines the domain's operational shape:

- New knowledge enters through `add_constraint`, `add_unknown_constraint`, or `add_bounded_ranges`.
- Queries use `eval_condition`, `get_ec_bounds`, `sval_constrained_p`, and `get_equiv_class_by_svalue`.
- State reduction happens through `purge`, `on_liveness_change`, `purge_state_involving`, and `canonicalize`.
- Cross-state operations use `merge`, `for_each_fact`, and `replay_call_summary`.
- Integrity is intended to be checked by `validate`.

The design separates normalized internal facts from source-language comparisons. External callers use GCC `tree_code` relations such as `EQ_EXPR` or `LT_EXPR`; internally, the manager reduces them to equivalence-class merges plus `constraint_op` relations.

## Dependencies

- Analyzer types: `svalue`, `region_model_manager`, `call_summary_replay`, `logger`.
- GCC primitives: `tree`, `pretty_printer`, `gswitch`, JSON/text-art helpers, and GCC hash/vec containers.
- `bounded_ranges` hashing integrates with GCC's `default_hash_traits`.
- The header assumes analyzer-wide helpers from `common.h`, especially hash traits and shared forward declarations.

## Integration Points

- Region-model execution uses `constraint_manager` to refine and test path feasibility.
- Switch/case reasoning integrates through `bounded_ranges_manager::make_case_label_ranges`.
- Summary replay and interprocedural propagation integrate through `replay_call_summary`.
- State merging integrates through `merge` and the `fact_visitor` traversal API.
- Logging, dumps, JSON serialization, and text-art widgets make this domain visible to debugging and diagnostic tooling.

## Risks

- Index-based `equiv_class_id` references are efficient but fragile during deletion or merger; all mutation paths must renumber dependents correctly.
- Equality, ordering, and bounded ranges are split across multiple storage forms, so invariants can drift if updates are incomplete.
- `equiv_class` allows multiple constant-typed representations of the same value and tracks only the last-added constant explicitly, which creates subtle canonicalization pressure.
- Consolidated `bounded_ranges` pointers are relied on for equality in some paths; this only works if all instances come through the manager.
- The template `purge` API makes correctness depend on caller-supplied predicates that must align with constraint-manager invariants.

## Test/Build Signals

- The header itself contains no tests, but it clearly anticipates heavy internal validation through `validate`, canonicalization, and rich dump methods.
- Public APIs are structured for both checking builds and debugging builds: JSON/text-art support is part of the declared surface rather than an afterthought.
- The presence of merge and replay hooks indicates this domain is central enough that regressions would surface in multiple analyzer subsystems, not only in local unit logic.
