# Research: sources/gcc/gcc/tree-ssa-threadupdate.cc

## Purpose
`tree-ssa-threadupdate.cc` is the CFG/SSA mutation backend for jump threading. The discovery passes register threading opportunities as paths; this file validates, groups, duplicates, redirects, and retunes profile data so those paths become real control-flow rewrites while preserving SSA and PHI semantics.

## Important APIs and data structures
The file is centered on path registries:
- `jt_path_registry` is the common base class. It stores queued paths in `m_paths`, owns a `jump_thread_path_allocator`, records threading statistics, validates/cancels paths, and dispatches to an `update_cfg` implementation.
- `fwd_jt_path_registry` handles forward-threader paths using a custom block copier tuned for duplicating one or two source blocks.
- `back_jt_path_registry` handles backward-threader paths using the generic region copier.

Supporting structures include:
- `jump_thread_edge` paths attached temporarily to edge `aux` fields.
- `redirection_data`, which groups all incoming edges that thread through the same path/final destination and caches up to two duplicate blocks.
- `ssa_local_info_t`, holding the current block being processed, shared template block state, duplicate-block bitmap, profile-correction flags, and statistics.
- `removed_edges`, a hash set of deleted edges used to invalidate queued paths.

Key helper APIs are extensive: `remove_ctrl_stmt_and_useless_edges`, `create_block_for_threading`, `copy_phi_args`, `update_destination_phis`, `compute_path_counts`, `update_profile`, `ssa_fix_duplicate_block_edges`, `thread_block_1`, `thread_through_loop_header`, `mark_threaded_blocks`, `duplicate_thread_path`, `estimate_threading_killed_stmts`, and the registry methods `register_jump_thread` and `thread_through_all_blocks`.

## Control flow
The common entry point is `jt_path_registry::thread_through_all_blocks(bool peel_loop_headers)`. It returns immediately if no paths are queued, otherwise resets statistics, calls the virtual `update_cfg`, emits a statistics counter, and marks loop state dirty if any threading occurred.

For forward threading, `fwd_jt_path_registry::update_cfg` first removes paths that mention deleted edges or blocks that can no longer be duplicated. Then `mark_threaded_blocks` attaches candidate paths to incoming edges, cancels overlapping or size-inappropriate paths, checks PHI compatibility for joiner cases, and notes blocks whose predecessors carry thread requests.

It then initializes original/copy tables, processes threaded blocks in postorder with `thread_block`, and finally handles loop-header-specific threading with `thread_through_loop_header`. `thread_block_1` is the main forward mutator: it builds a `redirection_data` hash table keyed by unique path shape, creates duplicate blocks (including a reusable template for the first copied block), wires successor edges and PHIs, redirects original incoming edges to duplicates, and merges/rebalances profile data.

For backward threading, `back_jt_path_registry::update_cfg` repeatedly pops one queued path, rejects duplicates from the same starting edge or invalid paths, converts the path into a single-entry multiple-exit region, and calls `duplicate_thread_path`. That routine uses the generic `copy_bbs` infrastructure, redirects off-path exits back to the original CFG, updates profile counts, removes the last conditional, reconnects the copied region to the chosen exit, redirects the entry edge to the copied region, fixes PHIs, and then adjusts any remaining queued paths that shared the old prefix.

Across both modes, path registration happens earlier through `jt_path_registry::register_jump_thread`, which runs `cancel_invalid_paths` before accepting a path. That validation enforces loop-shape restrictions, rejects null edges, and forbids certain latch/header crossings before loop optimizations have completed.

## Dependencies
This file depends on nearly every CFG/SSA maintenance subsystem: edge redirection, block duplication, loop metadata, dominance-info invalidation, profile-count/probability modeling, PHI construction, copy tables, and vectorizer loop assumptions.

It is directly coupled to both discovery sides:
- `tree-ssa-threadedge.cc` provides forward paths and calls `estimate_threading_killed_stmts`.
- `tree-ssa-threadbackward.cc` provides backward paths via `back_jt_path_registry`.

The file also reaches into loop utilities (`set_loop_copy`, `create_preheader`, `mark_loop_for_removal`, `rescan_loop_exit`), which means CFG correctness here is inseparable from loop metadata correctness.

## Integration points
This is the central integration layer for jump threading. All discovery passes eventually funnel into:
- `jt_path_registry::register_jump_thread` to queue a path,
- `jt_path_registry::thread_through_all_blocks` to realize it.

Externally visible helpers include:
- `estimate_threading_killed_stmts`, used by the forward discovery heuristic.
- `determine_bb_domination_status`, used by the backward profitability logic.
- `free_dom_edge_info`, declared as an external dependency from dominator-related code.

The file also uses edge `aux` fields as a temporary integration channel between path registration and actual CFG mutation. That is a practical but delicate internal contract.

## Risks
This file carries the highest semantic risk in the work item because it performs the actual CFG surgery. Sensitive areas include:
- PHI argument repair when redirecting edges through duplicates, especially joiner paths and cases where constant propagation along the path changes the inserted PHI argument.
- Profile maintenance. `compute_path_counts` and `update_profile` contain substantial logic to avoid insane counts when multiple threading paths share a joiner but diverge later.
- Loop-shape preservation. Both forward and backward updaters have explicit restrictions to avoid creating irreducible regions, non-empty latches too early, or loops with multiple entries.
- Path invalidation. Queued paths may become stale after earlier CFG changes, so `removed_edges`, overlap checks, and candidate adjustment are necessary to avoid dangling edge references and malformed threading.
- Debug/copy interactions. The forward updater preserves debug statements in copied and no-copy blocks, but only through narrowly tailored code paths.

The file contains many fallback cancellations rather than attempting heroic recovery, which is a sign that miscompilation risk is taken seriously.

## Test/build signals
The file has broad internal diagnostics:
- `dump_jump_thread_path`, `debug`, and many `TDF_DETAILS` messages for path registration/cancellation and profile decisions.
- `verify_jump_thread` for copied-region shape checking in checking builds.
- assertions around rewiring, PHI handling, and edge redirection.
- the statistics counter `"Jumps threaded"`.

Behavioral regression signals should focus on:
- overlapping/joiner paths,
- loop-header threading,
- backward-path duplication,
- profile sanity after threading,
- PHI correctness on redirected edges,
- cases where threading kills statements and should increase duplication budget.

Successful builds also require that the implementation continue to satisfy the declarations in `tree-ssa-threadupdate.h` and the expectations of both forward and backward threader clients.
