# Research: sources/gcc/gcc/tree-into-ssa.cc

## Purpose
`tree-into-ssa.cc` is GCC's core implementation for building SSA form from non-SSA GIMPLE and for incrementally repairing SSA after later passes mutate definitions, PHIs, or virtual operands. It owns both the initial `pass_build_ssa` pipeline and the `update_ssa` machinery used by optimization passes that insert new definitions or invalidate existing SSA webs.

## Important APIs and Data Structures
The file revolves around `common_info`, `var_info`, and `ssa_name_info`, which track `current_def`, PHI-placement state, and per-name/per-symbol def/live-in bitmaps. `def_blocks` stores `def_blocks`, `phi_blocks`, and `livein_blocks` for PHI insertion heuristics. Global work sets include `old_ssa_names`, `new_ssa_names`, `symbols_to_rename_set`, `symbols_to_rename`, `blocks_to_update`, `blocks_with_phis_to_rewrite`, and `names_to_release`.

Key exported APIs are:
- `get_current_def` / `set_current_def` for manipulating the current reaching definition map.
- `create_new_def_for` plus `add_new_name_mapping` support for registering replacement chains during incremental updates.
- `mark_virtual_operands_for_renaming`, `mark_virtual_operand_for_renaming`, and `mark_virtual_phi_result_for_renaming` for passes that destroy or rewrite memory SSA.
- `need_ssa_update_p`, `name_registered_for_update_p`, `release_ssa_name_after_update_ssa`, `delete_update_ssa`, and `update_ssa`.

The implementation uses two dominator walkers: `rewrite_dom_walker` for whole-function SSA construction and `rewrite_update_dom_walker` for incremental repair. `mark_def_dom_walker` does the earlier scan that records defs and uses for PHI placement.

## Control Flow
Initial SSA construction is driven by `pass_build_ssa::execute`:
1. Initialize operand caches and SSA-renamer state.
2. Compute dominators and dominance frontiers.
3. Walk blocks with `mark_def_dom_walker` so `mark_def_sites` can record definition blocks and live-in uses.
4. Insert PHIs with `insert_phi_nodes`, using `compute_idf` and `prune_unused_phi_nodes`.
5. Rename the function with `rewrite_blocks(..., REWRITE_ALL)`, where `rewrite_dom_walker` registers PHI results, rewrites statement uses to reaching defs, creates new SSA names for defs, updates successor PHI arguments, then unwinds `block_defs_stack`.
6. Finalize renamer state and normalize temporary SSA names.

Incremental repair is driven by `update_ssa(update_flags)`:
1. Validate that no released SSA names remain in use when checking is enabled.
2. Initialize update state if needed, including the old/new name bitmaps and the replacement table.
3. Mark interesting definition/use sites from replacement mappings and symbol-renaming requests.
4. Optionally compute dominance frontiers and insert updated PHIs with `insert_updated_phi_nodes_for`.
5. Reset `current_def` for tracked names/symbols.
6. Rewrite affected blocks with `rewrite_blocks(..., REWRITE_UPDATE)` or the smaller `REWRITE_UPDATE_REGION` mode.
7. Dump stats if enabled and tear down temporary state with `delete_update_ssa`.

## Dependencies
The file depends on GCC middle-end infrastructure: `gimple.h`, `ssa.h`, `tree-cfg.h`, `tree-dfa.h`, `tree-ssa.h`, `gimple-iterator.h`, `domwalk.h`, dominance analysis, bitmap/sbitmap utilities, operand caches, debug bind helpers, and ASan-specific hooks (`asan.h`, `attr-fnspec.h`). It assumes operand caches are current before rewriting and explicitly asserts against modified stmts in `initialize_flags_in_bb`.

## Integration Points
This file is a central service point for other optimization passes. Passes that introduce new defs call `create_new_def_for`; passes that destroy loops or statements with virtual defs mark those names for renaming and later call `update_ssa`. `pass_build_ssa` provides the `ssa` pass in GCC's pass pipeline and publishes `PROP_ssa`. Incremental SSA repair integrates with debug bind generation, default defs, abnormal-edge PHIs, and later loop-closed SSA repair paths.

## Risks
The implementation is stateful and relies on many global temporaries scoped to the current function. Mispaired initialization/cleanup, stale operand caches, or missing `mark_*_for_renaming` calls can silently corrupt SSA. The region-limited update path is subtle: it shrinks work by walking only a dominator-confined subset, so incorrect block marking can miss rewrites. Debug stmts get special-case handling because manufacturing default defs there can perturb code generation; that path is intentionally conservative and may drop debug values instead.

## Test and Build Signals
`pass_build_ssa` requires `PROP_cfg`, provides `PROP_ssa`, and schedules `TODO_remove_unused_locals` afterward, which is a strong build-pipeline signal that this is foundational SSA setup. The file contains extensive dump/debug entry points (`dump_tree_ssa`, `dump_tree_ssa_stats`, `dump_update_ssa`, `debug_*`) and internal checking assertions, indicating that correctness is usually validated through compiler self-checking, dump inspection, and regression tests that exercise later passes relying on valid SSA.
