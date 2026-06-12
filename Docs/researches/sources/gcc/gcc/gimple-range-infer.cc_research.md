# Research: sources/gcc/gcc/gimple-range-infer.cc

## Purpose
This file implements ranger's inference side channel. It detects statement-induced operand facts such as non-nullness from dereferences, inferred argument ranges from internal `ASSUME` calls, and limited backward ranges from simple range-ops, then stores those facts per basic block so later range queries can intersect them into normal edge and dominance reasoning.

## Important APIs/Data Structures
The file defines the global `infer_oracle`, a `non_null_wrapper` helper used by static callbacks, the `non_null_loadstore` walker callback, and the full implementation of `gimple_infer_range` and `infer_range_manager`.

`gimple_infer_range::check_assume_func` is important because it maps actual arguments in `IFN_ASSUME` calls to default defs in the callee-like assume function and imports their global ranges back as inferred ranges on the caller side.

`infer_range_manager` stores per-block linked lists of `exit_range` nodes, a bitmap of discovered names, a cache of per-name nonzero ranges, and an optional `m_seen` bitmap controlling immediate-use scans.

## Control Flow
`gimple_infer_range(gimple *s, range_query *q, bool use_rangeops)` is the discovery entry point. It ignores PHIs, defaults to the global query if necessary, and then performs several targeted passes:

- For calls, it looks at `nonnull` and `nonnull_if_nonzero` attributes and records nonzero pointer facts.
- For internal `IFN_ASSUME` calls, it imports callee-side default-def global ranges through `check_assume_func`.
- When null-pointer-check deletion is enabled, it walks load/store operands and records non-null facts for dereferenced addresses in address spaces where zero dereference is invalid.
- If `use_rangeops` is enabled, it invokes `gimple_range_op_handler` on statements with exactly one symbolic operand and one constant-like operand, then uses `op1_range` or `op2_range` to infer a narrowed use-range.

`infer_range_manager::add_ranges` filters discovered facts by intersecting them with the currently known operand range at the statement, then stores only the facts that actually tighten something. Later, `has_range_p` and `maybe_adjust_range` answer whether a block has an inferred range for a name and intersect it into a working range.

If the manager was created in on-demand mode, `register_all_uses` lazily scans all immediate uses of a queried SSA name, constructs `gimple_infer_range` for each use statement, and stores any matching facts.

## Dependencies
The implementation depends on CFG and SSA APIs, tree attribute handling, load/store walking, internal function IDs such as `IFN_ASSUME`, and ranger's range-op inversion helpers. It also relies on `flag_delete_null_pointer_checks` and target address-space hooks to decide when dereferences imply non-nullness.

## Integration Points
This code feeds directly into `ranger_cache`. The cache invokes `infer_oracle().add_ranges` and `infer_oracle().maybe_adjust_range` while computing block and edge values. The inference objects also reuse `range_query` so their inferred facts are clipped against whatever the current known range already is, which keeps the side channel consistent with the main ranger state.

## Risks
The inference logic is intentionally heuristic. It only handles a limited set of attribute forms, only uses range-op inversion when there is exactly one symbolic operand, and depends on flag settings for non-null inference. That keeps compile time bounded but means many semantically valid inferences are never represented.

There are also truncation and freshness concerns. `gimple_infer_range` can store only a small fixed number of facts, and on-demand use scanning means different clients may populate the oracle at different times depending on query order.

## Test/Build Signals
The file contains detailed dump printing for inferred `ASSUME` ranges and on-exit updates, as well as explicit references to optimizer flags and historical PR motivation in comments. That suggests correctness is primarily verified through GCC regression tests involving `nonnull`, `ASSUME`, dereference-based null checks, and passes that depend on side-effect range tightening.
