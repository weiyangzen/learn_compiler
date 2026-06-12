# Research: sources/gcc/gcc/tree-ssa-threadbackward.cc

## Purpose
`tree-ssa-threadbackward.cc` implements the backward SSA jump threader. Instead of starting from an incoming edge and simplifying forward through a candidate block, it starts from a terminating conditional or switch, walks backward through definitions that can determine that branch, and registers profitable paths to be duplicated later by the backward path registry.

## Important APIs and data structures
The file introduces three core classes:
- `back_threader_registry`, a thin subclass of `back_jt_path_registry`, converts a discovered vector of basic blocks plus a chosen taken edge into the `jump_thread_edge` path format consumed by CFG update code.
- `back_threader_profitability`, which models whether a path is worth threading. It tracks speed-vs-size mode, estimated instruction duplication, whether the path threads through a latch, whether multiway branches appear on the path, and hotness indicators.
- `back_threader`, the main search engine. It owns the current reverse path (`m_path`), a visited-block set, the bitmap of imported SSA names (`m_imports`), the last control statement being explained, a `gimple_ranger`, mode flags, and a pass-instance discriminator for debug counters.

Important methods include `maybe_thread_block`, `find_paths_to_names`, `find_taken_edge[_cond/_switch]`, `maybe_register_path`, `thread_blocks`, and the profitability queries `possibly_profitable_path_p` and `profitable_path_p`.

## Control flow
Execution starts in one of the pass objects at the bottom of the file:
- `pass_early_thread_jumps` runs in size-oriented mode.
- `pass_thread_jumps` runs in speed mode without resolving unknown SSA names.
- `pass_thread_jumps_full` runs in speed mode and uses the ranger to resolve unknown SSA ranges.

All three construct a `back_threader` and call `thread_blocks()`. That routine scans every basic block with more than one successor and calls `maybe_thread_block`.

`maybe_thread_block` filters to blocks ending in `GIMPLE_COND` or `GIMPLE_SWITCH`, seeds `m_imports` with the SSA uses of the final control statement, and starts a backward search with `find_paths_to_names`.

`find_paths_to_names` is the heart of the file. It recursively walks predecessors while:
- maintaining the current reverse path,
- expanding the set of interesting SSA names that still need definitions,
- adding newly discovered imports,
- modeling PHI edge renaming when stepping across predecessors,
- limiting search space with `param_max_jump_thread_paths`,
- stopping when loops change in ways the backward copier cannot handle.

At each extension, it first asks `back_threader_profitability::possibly_profitable_path_p` whether the partial path is small enough and structurally sane enough to continue. If the current path already determines the outgoing edge, `maybe_register_path` calls `find_taken_edge`, checks full profitability with `profitable_path_p`, consults debug counters, and registers the path through `m_registry`.

Finally, `thread_blocks` calls `m_registry.thread_through_all_blocks(true)` so the generic backward jump-thread CFG updater in `tree-ssa-threadupdate.cc` can duplicate the registered paths.

## Dependencies
The strongest dependency is on range reasoning. `find_taken_edge_cond` and `find_taken_edge_switch` build a `path_range_query` over `gimple_ranger` to determine whether a path makes the terminating statement constant or unreachable. The file also depends on loop metadata, loop domination queries (`determine_bb_domination_status` from `tree-ssa-threadupdate.cc`), vectorizer loop-assumption cleanup, and debug counters.

The implementation is tightly coupled to the thread-update interface through `back_jt_path_registry` and `jump_thread_edge` concepts declared in the thread-update headers.

## Integration points
This file integrates with the rest of jump threading in two major ways:
- It produces registered thread paths for `back_jt_path_registry`, but does not mutate CFG itself.
- It exposes three pass constructors through `make_pass_thread_jumps`, `make_pass_thread_jumps_full`, and `make_pass_early_thread_jumps`.

It also shares policy with the forward threader: profitability limits reuse the same tuning parameters for instruction duplication and path-count bounds, and the comments explicitly compare backward heuristics to the forward threader's `estimate_threading_killed_stmts`.

## Risks
The main risk is combinatorial search. `find_paths_to_names` can expand aggressively through predecessor combinations, so the file relies on `param_max_jump_thread_paths`, visited-block filtering, and profitability prechecks to avoid exponential blowups.

Correctness-sensitive areas include:
- PHI handling while searching backward, especially when imports are renamed per predecessor edge.
- Irreducible-loop creation when threading through latches.
- Loop-form damage before loop optimizations are finished, especially around empty latches and multiway branches.
- Dependence on ranger precision. In non-resolving mode, unknown names are treated as varying; in resolving mode, more threads are found but at higher compile-time cost.

Because the file only registers paths and defers duplication, some failures are structural rather than immediate: a path can be profitable here but still fail later if copying constraints are violated.

## Test/build signals
The file has strong dump support through `dump_path`, `maybe_register_path_dump`, `back_threader::dump`, and detailed profitability failure messages under `TDF_DETAILS`. It also gates registration with distinct debug counters (`back_thread1`, `back_thread2`, `back_threadfull1`, `back_threadfull2`), which makes pass behavior reproducible in debugging builds.

Build/runtime signals are also visible in the pass metadata: all three passes require `PROP_cfg | PROP_ssa`, and the speed-oriented variants request `TODO_update_ssa` while the early size-oriented pass also requests `TODO_cleanup_cfg` when changes occur. Comments in the file highlight profitability and loop-shape constraints, so good tests should cover latches, multiway branches, unreachable-path discovery, and ranger-vs-non-ranger behavior.
