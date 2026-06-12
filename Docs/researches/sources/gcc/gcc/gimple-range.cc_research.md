# Research: sources/gcc/gcc/gimple-range.cc

## Purpose
`gimple-range.cc` implements GCC's main GIMPLE range query engine. It provides both the general-purpose `gimple_ranger` with caching, inferred-range integration, and edge/block queries, and the lighter `dom_ranger` used during dominator-order VRP-style walks.

## Important APIs/Data Structures
For `gimple_ranger`, the key implementation areas are:
- Query entry points: `range_of_expr`, `range_of_stmt`, `range_on_entry`, `range_on_exit`, `range_on_edge`.
- Folding helpers: `fold_range_internal`, `fold_stmt`.
- Dependency precomputation: `prefill_name`, `prefill_stmt_dependencies`.
- Inference/caching hooks: `register_inferred_ranges`, `register_transitive_inferred_ranges`, `update_range_info`, `export_global_ranges`.
- Diagnostics: `dump_bb`, `dump`, `debug`.

The object couples `ranger_cache m_cache` with a shared relation oracle and an `auto_edge_flag non_executable_edge_flag` used to mark infeasible edges. `m_stmt_list` is a stack-like vector used to avoid deep recursive dependency evaluation by doing an explicit traversal of defining statements.

`dom_ranger` uses different storage:
- `m_global` for global ranges.
- `m_bb[bb->index]` for block-local contextual intersections inherited from dominators and incoming edge ranges.
- `m_freelist` plus `bitmap_obstack` to reuse `ssa_lazy_cache` objects efficiently across block traversal.

## Control Flow
`gimple_ranger` constructor shares its cache oracle with the base query object, optionally enables tracing, sizes `m_stmt_list`, and under checking verifies that its synthetic `non_executable_edge_flag` is clear on every CFG edge.

`range_of_expr` handles three main cases:
1. Non-SSA expressions use `get_tree_range`.
2. SSA names without statement context consult global range info, possibly compute the defining statement, and optionally intersect with the current block's entry cache.
3. SSA names with statement context inspect whether the definition is in the same block, using `range_of_stmt`, block-entry information, or cache data as appropriate.

`range_on_entry`, `range_on_exit`, and `range_on_edge` layer block/edge context on top of base statement or global values. `range_on_edge` additionally honors abnormal-edge restrictions, non-executable-edge marking, inferred non-null refinement, and edge-specific exported ranges from the cache.

`range_of_stmt` is the central statement evaluator:
1. Start undefined.
2. Determine the effective LHS SSA name when needed.
3. Reuse cached global range info when current.
4. If uncached, call `prefill_stmt_dependencies` to populate prerequisite operands iteratively.
5. Fold the statement with `fold_range_internal`.
6. Intersect with any existing cached global range and store the result back into `m_cache`.

`prefill_stmt_dependencies` is an important compile-time control mechanism. It explicitly walks the dependency graph of supported range ops and PHIs using `m_stmt_list`, inserts `NULL_TREE` markers to signal postorder folding, and computes intermediate operand ranges without recursing through the public API.

`register_inferred_ranges` and `register_transitive_inferred_ranges` integrate the ranger with the inferred-range oracle: first export a newly computed LHS range if it is useful, then apply or discover statement-local inferred constraints that can propagate through later statements in the same block.

`enable_ranger` and `disable_ranger` manage per-function ranger lifetime via `function::x_range_query`.

`dom_ranger` follows a different flow. `pre_bb` builds the contextual range set active for a block from its single predecessor edge and immediate dominator context; queries then intersect global ranges with that block context; `post_bb` releases the contextual cache back to a freelist. `range_of_stmt` folds a statement once, merges the result into `m_global`, and exports non-varying ranges with `set_range_info`.

## Dependencies
This file depends on nearly every ranger subsystem: caches, GORI edge reasoning, relation-aware folding, inferred-range oracles, SSA utilities, CFG traversal, SCEV, `set_range_info`, and dump/tracing infrastructure. It also uses generic GIMPLE simplification via `gimple-fold.h` and walk utilities.

## Integration Points
`gimple_ranger` is the core service consumed by:
- path-sensitive queries in `gimple-range-path.cc`,
- PHI cycle analysis in `gimple-range-phi.cc`,
- tracing/dump support in `gimple-range-trace.cc`,
- ranger selftests in `gimple-range-tests.cc`,
- any pass that attaches the ranger to `function::x_range_query`.

`dom_ranger` is explicitly documented as the ranger used by fast VRP during a dominator walk.

## Risks
This file carries most of the subsystem's correctness and compile-time risk. Cache invalidation and stale-range handling are delicate, which is why `update_range_info` marks names stale and `range_of_stmt` intersects newly folded values with existing cache state. `prefill_stmt_dependencies` avoids recursion depth but depends on precise support checks for range-ops and PHIs; unsupported statements silently stop dependency expansion. Context mixing is another risk: `range_of_expr`, `range_on_entry`, `range_on_exit`, and `range_on_edge` all mean slightly different things, and bugs here would surface as subtle over- or under-refinement.

## Test/Build Signals
Tracing hooks are integrated throughout with `range_tracer`. Debug dumping can print per-block global and edge-exported ranges. The ranger selftests are built through `gimple-range-trace.cc`, and `export_global_ranges` provides an observable signal by materializing computed ranges into SSA metadata.
