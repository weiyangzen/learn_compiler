# Research: sources/gcc/gcc/df-core.cc

## Purpose
`df-core.cc` is the backbone of GCC's RTL dataflow framework. It manages the global `df` instance, problem registration and dependency ordering, pass-level initialization/finalization, worklist-based fixed-point solving, region/sub-CFG analysis, dirty-state tracking, block-info storage, verification hooks, and a large set of lookup/dump utilities over DF refs and solutions.

## Important APIs/data structures
- Global engine state: `class df_d *df`, `df_bitmap_obstack`, `reg_obstack`.
- Problem lifecycle: `df_add_problem`, `df_remove_problem`, `df_finish_pass`, `df_analyze_problem`, `df_analyze`, `df_analyze_loop`.
- Pass entry points: `make_pass_df_initialize_opt`, `make_pass_df_initialize_no_opt`, `make_pass_df_finish`.
- Solver internals: `df_worklist_dataflow`, `df_worklist_dataflow_doublequeue`, `df_worklist_propagate_forward`, `df_worklist_propagate_backward`.
- Region/dirty-state APIs: `df_set_blocks`, `df_mark_solutions_dirty`, `df_get_bb_dirty`, `df_set_bb_dirty`, `df_compact_blocks`, `df_bb_replace`, `df_bb_delete`.
- Query helpers: `df_get_n_blocks`, `df_get_postorder`, `df_simple_dataflow`, `df_find_def`, `df_find_use`, `df_reg_defined`, `df_reg_used`, `df_find_single_def_src`.
- Diagnostics: `df_verify`, `df_dump`, `df_dump_region`, `df_dump_start`, `df_insn_debug`, `debug_df_reg`, etc.

## Control flow
Initialization begins in `rest_of_handle_df_initialize`, which allocates the global engine, initializes bitmap obstacks, installs the scan problem plus permanent LR/LIVE problems, computes register liveness scaffolding, and scans blocks. This is wrapped as two passes that differ only by optimization-level gate.

Problem registration via `df_add_problem` recursively installs dependent problems first, then keeps `problems_in_order` sorted by problem id so later analyses can rely on prerequisite ordering. `df_set_blocks` optionally narrows analysis to a subset CFG region, resetting or freeing per-problem block data as needed and marking all non-scan solutions dirty.

`df_analyze` recomputes forward and backward postorder arrays, prunes unreachable or out-of-region blocks, and delegates to `df_analyze_1`. That function processes deferred rescans, verifies state, and reruns each dirty problem using `df_analyze_problem`, which sequences per-problem allocation, local transfer-function computation, solver execution, finalization, and optional checking hooks.

The generic solver is `df_worklist_dataflow_doublequeue`: a double-queue iterative algorithm over reverse-postorder indices, augmented with visit/change ages so confluence is recomputed only when relevant predecessor/successor blocks have changed. Direction-specific propagation helpers call the problem's `con_fun_n`, `con_fun_0`, and `trans_fun`, then enqueue affected neighbors.

Finalization via `df_finish_pass` removes optional problems, clears changeable flags, processes deferred rescans, resets region focus, and optionally re-verifies transfer functions. `rest_of_handle_df_finish` eventually frees all per-problem resources and destroys the engine.

## Dependencies
- Depends on RTL core, CFG analysis, loops, emission, and DF problem definitions from `df.h`, `cfganal.h`, `cfgloop.h`, `tree-pass.h`.
- Assumes scan/live/reaching-def/etc. problem implementations exist in companion DF files.
- Uses GCC bitmap, vec, timevar, and checking infrastructure extensively.

## Integration points
- Nearly every RTL optimization pass between `pass_df_initialize` and `pass_df_finish` depends on this engine.
- DF problem modules register themselves here and plug in transfer/confluence/finalize functions.
- Supports both standard built-in problems and ad hoc user problems through `df_simple_dataflow`.
- DCE, schedulers, register allocation, and verification/debug dumps all consume services from this file.

## Risks
- The engine has many incremental-update modes; using immediate rescanning, deferred rescanning, or no rescanning incorrectly can leave chains or transfer functions stale.
- Problem ordering is implicit in problem ids and dependency declarations; mistakes there can produce subtly wrong solutions.
- Region analysis via `df_set_blocks` is easy to invalidate if later block reordering is not followed by refreshed block sets.
- As a shared global subsystem, bugs here cascade widely across RTL optimization and code generation.

## Test/build signals
- Rich checking hooks exist throughout: verification entry points, transfer-function verifiers, CFG cleanliness checks, and numerous assertions.
- Solver statistics are dumped when `dump_file` is active.
- Broad backend regression coverage is the real validation mechanism because this engine underpins many passes and target paths.
