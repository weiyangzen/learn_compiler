# Research: sources/gcc/gcc/gimple-range-gori.cc

## Purpose
This file implements GCC's outgoing-range reasoning engine. It lazily builds same-block SSA dependency chains, maps blocks to exported and imported edge-sensitive names, and computes the range of a requested SSA name on a specific outgoing edge by propagating branch outcomes backward through supported statements.

## Important APIs/Data Structures
`range_def_chain` owns the def-chain bitmaps and import sets. Its `register_dependency` logic records direct dependencies, merges nested same-block dependency chains, and classifies outside-block contributors as imports.

`gori_map` stores per-block export/import bitmaps in `m_outgoing` and `m_incoming` plus a global `m_maybe_variant` summary. `calculate_gori` populates those maps by inspecting the terminating `gcond` or `gswitch` and walking dependency chains for the relevant operands.

`gori_compute` is the execution engine. Important methods include `compute_operand_range`, `compute_operand_range_switch`, `compute_operand1_range`, `compute_operand2_range`, `compute_operand1_and_operand2_range`, `compute_logical_operands`, `logical_combine`, `refine_using_relation`, `may_recompute_p`, and `edge_range_p`.

The file also implements the public helpers `gori_on_edge` and `gori_name_on_edge`, plus the internal `gori_stmt_info`, `gori_calc_operands`, and `gori_name_helper` helpers for recursive operand extraction.

## Control Flow
Static analysis starts with `gori_map::calculate_gori`. For conditional branches it collects the supported SSA operands of the final comparison; for switches it considers the switch index when the successor count is within `param_vrp_switch_limit`. `maybe_add_gori` adds the name itself, all same-block dependencies, and any external imports needed to recompute them.

Dynamic edge evaluation starts in `gori_compute::edge_range_p`. The method rejects non-executable edges, asks the base `gimple_outgoing_range` for the branch-result range on that edge, and then chooses one of two paths. If the requested name is a direct export of the source block, it invokes `compute_operand_range` to back-solve the value from the branch outcome. If not, but the name is cheaply recomputable from exported dependencies, it simply folds the defining statement on that edge via `fold_range`.

`compute_operand_range` is recursive. It handles switches specially, derives operand relations when both operands are symbolic, detects whether the target name is a direct operand or hidden behind dependency chains, and either computes the inverse operand range directly or recursively pushes the derived range into the defining statement of the relevant operand. Logical `&&` and `||` expressions use `compute_logical_operands` plus `logical_combine` to model both true and false paths rather than treating the result as an ordinary binary operator.

`refine_using_relation` is a precision path that tightens operand ranges when a nontrivial relation between two symbolic operands is known and one operand is in the def-chain of the other.

## Dependencies
The file depends on ranger's fold layer, generic range operators, relation abstractions, and the edge-range base class. It also uses CFG dominance concepts indirectly through the cache/query layer that supplies operand ranges.

## Integration Points
GORI is integrated into multiple ranger surfaces:

- `ranger_cache` consults `has_edge_range_p` to decide whether a name needs block-entry caching at all.
- `ranger_cache::edge_range` intersects normal exit values with GORI-produced edge restrictions.
- `fur_source::register_outgoing_edges` asks GORI for exported boolean values so relation facts can be attached to individual edges.
- `gori_on_edge` and `gori_name_on_edge` provide lightweight helper APIs for clients that want outgoing ranges without constructing a full `ranger_cache`.

## Risks
The file explicitly fights exponential behavior. `param_ranger_logical_depth` caps def-chain recursion, `m_recompute_depth` caps recomputation depth in large CFGs, and logical operand processing only accepts certain singleton-LHS cases when exploring bulk operand sets. Precision is therefore intentionally sacrificed in complex cases.

Another risk is context sensitivity. Backward range solving is only as good as the `range_query` passed in. If imports are weak or stale, exported edge results become weaker. The code also contains many branch-specific assumptions, such as switch handling only for integers and same-block recursion for helper APIs like `gori_name_on_edge`.

## Test/Build Signals
The file has dedicated tracing support (`range_tracer`, `RANGER_DEBUG_GORI`), detailed assertions, and multiple algorithmic guardrails, all of which indicate performance and correctness bugs are expected to surface through dump inspection and regression tests. The absence of local test code means behavior is validated through GCC optimization tests that exercise branch-based range narrowing.
