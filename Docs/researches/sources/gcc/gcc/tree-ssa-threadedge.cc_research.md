# Research: sources/gcc/gcc/tree-ssa-threadedge.cc

## Purpose
`tree-ssa-threadedge.cc` implements the forward SSA jump-threading discovery logic. It examines outgoing edges, records temporary equivalences created by traversing a specific edge into a candidate destination block, simplifies statements and terminal control flow under that edge-specific context, and registers threadable paths with a path registry for later CFG/SSA rewriting.

## Important APIs and data structures
Global state includes `stmt_count`, used to enforce code-growth limits, and `ssa_name_values`, a per-SSA value table that temporarily records discovered equivalences.

The main class is `jump_threader`, which owns:
- `dummy_cond`, a reusable temporary condition statement used during simplification,
- `m_registry`, a `fwd_jt_path_registry` that stores paths for later CFG update,
- `m_simplifier`, a callback object supplying pass-specific reasoning,
- `m_state`, a path-state object tracking temporary equivalences and recorded path blocks.

The supporting abstractions defined across this file and the paired header are:
- `jt_state`, which records the currently traversed path and provides hooks such as `register_equiv`, `register_equivs_edge`, `register_equivs_stmt`, and `record_ranges_from_stmt`.
- `jt_simplifier`, an interface for conditional/statement simplification.
- `hybrid_jt_simplifier`, which uses `gimple_ranger` plus `path_range_query` to derive singleton values or taken `CASE_LABEL_EXPR`s.

Key functions in this file include `potentially_threadable_block`, `record_temporary_equivalences_from_phis`, `record_temporary_equivalences_from_stmts_at_dest`, `simplify_control_stmt_condition[_1]`, `thread_around_empty_blocks`, `thread_through_normal_block`, `thread_across_edge`, and `thread_outgoing_edges`.

## Control flow
The top-level discovery API is `jump_threader::thread_outgoing_edges(basic_block bb)`. It skips work if jump threading is disabled, then looks for:
- a single successor leading to a potentially threadable block, or
- a two-way conditional whose true and/or false successors are potentially threadable.

Each candidate edge is passed to `thread_across_edge`. That routine pushes path state, initializes a fresh path and visited set, and first attempts `thread_through_normal_block` on the destination block.

`thread_through_normal_block` records edge-based equivalences from PHIs, then scans statements in the destination with `record_temporary_equivalences_from_stmts_at_dest`. That scan rejects volatile asm, unique internal builtins, `__builtin_constant_p`, and oversized duplication candidates. For suitable assignments and calls returning SSA names, it registers context-sensitive equivalences through `jt_state`.

If the terminal statement can be simplified to a constant or a specific switch label, the routine appends the taken edge to the path, optionally continues through empty forwarding blocks with `thread_around_empty_blocks`, and reports success.

If the destination itself cannot be decided, `thread_across_edge` still tries a joiner strategy: it duplicates the destination block as a joiner and probes each successor for a profitable continuation, either via `thread_around_empty_blocks` or another `thread_through_normal_block`. Successful paths are registered with the registry; failed paths are released.

Simplification logic is centered on `simplify_control_stmt_condition`. It rewrites operands using the temporary SSA value table, folds comparisons directly when possible, and otherwise delegates to the configured `jt_simplifier`. The recursive helper `simplify_control_stmt_condition_1` canonicalizes comparisons and repeatedly tries fold-plus-callback simplification with a bounded recursion depth.

## Dependencies
This file depends on the thread-update layer through `fwd_jt_path_registry`, `jump_thread_edge`, and `estimate_threading_killed_stmts`. It also depends on GCC folding and simplification infrastructure (`gimple_fold_stmt_to_constant_1`, `fold_binary`, `find_taken_edge`), SSA iterators, CFG queries, and the range engine (`gimple_ranger`, `path_range_query`) for the hybrid simplifier.

The default `jt_state` implementation is deliberately minimal; richer behavior is meant to come from subclasses supplied by callers. That makes the file a framework as much as an algorithm implementation.

## Integration points
The integration seam is the `jump_threader` object itself. Passes instantiate it with a `jt_simplifier` and `jt_state`, call `thread_outgoing_edges` on interesting blocks, and finally call `thread_through_all_blocks` to realize accumulated paths.

The file also exports helper utilities used elsewhere in the jump-threading pipeline:
- `propagate_threaded_block_debug_into`
- `single_succ_to_potentially_threadable_block`
- `set_ssa_name_value` plus the `SSA_NAME_VALUE` access macro declared in the header

The `hybrid_jt_simplifier` is another important integration point because it bridges the threader with ranger-based path reasoning without hard-coding that dependency into every simplifier implementation.

## Risks
The biggest correctness risk is temporary-context reasoning. The file mutates/use-substitutes SSA operands transiently, records edge-specific equivalences, and tries to infer constants under one edge while avoiding invalid assumptions after paths merge. The code contains several explicit exclusions (`__builtin_object_size`, `__builtin_constant_p`, unique builtins, volatile asm) because those contexts are easy to reason about incorrectly.

Compile-time and code-growth risk is managed through `stmt_count`, `param_max_jump_thread_duplication_stmts`, and extra credit from `estimate_threading_killed_stmts`, but this remains heuristic.

Joiner threading is especially fragile because it duplicates a block whose outgoing branch is not yet proven constant; the file treats that as a stopgap and relies on later CFG updating to preserve semantics.

Debug info is another risk area. `propagate_threaded_block_debug_into` copies debug binds from bypassed predecessor chains so PHI introduction does not lose variable bindings, but the logic is selective and intentionally ignores some markers.

## Test/build signals
The file emits detailed dump output for statement-count growth, path registration, and path dumps under `dump_file`. Its API shape also exposes obvious test seams: one can test `thread_outgoing_edges` for path discovery and `thread_through_all_blocks` for whether those paths become CFG changes.

The presence of defensive exclusions and historical comments suggests valuable test cases include:
- PHI-created equivalences,
- empty forwarding blocks,
- joiner blocks,
- `__builtin_constant_p` and `__builtin_object_size`,
- volatile asm and unique internal builtins,
- debug-bind preservation across threaded paths.

Build-wise, the file requires a CFG+SSA environment and expects a caller-supplied simplifier/state pair, so integration failures typically show up as missing path registration, over-threading, or stale debug/range behavior rather than straightforward compile errors.
