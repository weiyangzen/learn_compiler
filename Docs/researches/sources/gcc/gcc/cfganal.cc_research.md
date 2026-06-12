# Research: sources/gcc/gcc/cfganal.cc

## Purpose
`cfganal.cc` implements low-level CFG analysis utilities for GCC. Its responsibilities include DFS backedge marking, reachability marking, dense edge-list construction, control-dependence computation, fake-exit normalization for noreturn or infinite-loop regions, several block-order computations, and bitmap-based dominance/dataflow helpers.

## Important APIs/Data Structures
- `depth_first_search`: private helper for reverse-graph traversal used when connecting infinite loops to the exit block. It maintains a block stack and a visited bitmap.
- `mark_dfs_back_edges`: assigns `EDGE_DFS_BACK` by explicit DFS using preorder/postorder numbering arrays and an `edge_iterator` stack.
- `edge_list` support: `create_edge_list`, `verify_edge_list`, `find_edge`, `find_edge_index`.
- `control_dependences`: stores an edge list in `m_el`, allocates per-block bitmaps in `control_dependence_map`, and walks post-dominator chains to mark dependence on each non-abnormal edge.
- Exit normalization helpers: `add_noreturn_fake_exit_edges`, `connect_infinite_loops_to_exit`, `dfs_find_deadend`.
- Order computation: `post_order_compute`, `inverted_rev_post_order_compute`, `pre_and_rev_post_order_compute_fn`, `rev_post_order_and_mark_dfs_back_seme`.
- Dominance/dataflow utilities: `compute_dominance_frontiers`, `compute_idf`, bitmap union/intersection over predecessor/successor sets.

## Control Flow
- Backedge marking performs an explicit stack-based DFS from the entry successor edge, clearing any prior `EDGE_DFS_BACK` flags, assigning preorder/postorder numbers, and marking an edge as a backedge when the destination is still active on the DFS stack.
- Reachability starts from every entry successor, sets `BB_REACHABLE`, and flood-fills through successors. `verify_no_unreachable_blocks` reruns that analysis and asserts every block is marked.
- Edge-list construction first counts all successor edges between entry and exit, allocates a dense array, then records every edge in traversal order. Verification cross-checks both CFG directions against the dense map and also searches for spurious entries.
- Control-dependence construction filters out abnormal edges, initializes a bitmap per block, then for each edge walks from destination up the post-dominator chain until the source’s immediate post-dominator, marking the traversed blocks as dependent on that edge.
- Fake-exit connection first gives true noreturn blocks fake exits, then performs reverse reachability from exit. When a region remains unreachable from exit, `dfs_find_deadend` heuristically finds a block that can serve as a dead-end representative and the code inserts a fake edge from that block to exit, repeating until all regions become reverse-reachable.
- `post_order_compute` and `pre_and_rev_post_order_compute_fn` use iterative DFS over successor edges; `inverted_rev_post_order_compute` traverses predecessor edges and contains extra logic to cover infinite-loop regions without mutating CFG.
- `rev_post_order_and_mark_dfs_back_seme` is the most specialized traversal. It works on a SEME region, detects SCCs/loop headers, marks DFS backedges, and optionally emits an RPO where SCC members are contiguous to improve iterative dataflow behavior.

## Dependencies
- Core GCC CFG services from `backend.h` and `cfghooks.h`, including block/edge iterators, edge creation/removal, and fixed entry/exit blocks.
- Loop and dominator infrastructure from `cfgloop.h` and dominance queries such as `get_immediate_dominator`.
- Bitmap and vector utilities (`auto_sbitmap`, `bitmap_head`, `auto_vec`, `vec`, `bitmap_obstack`).
- Timing and diagnostics infrastructure via `timevar.h` and `diagnostic.h`.

## Integration Points
- CFG cleanup and optimization passes consume `find_edge`, RPO/preorder helpers, and fake-exit normalization.
- DCE and dependence-aware passes consume `control_dependences`, `compute_dominance_frontiers`, and `compute_idf`.
- Loop-related analyses depend on `EDGE_DFS_BACK` and on the SCC-aware SEME traversal.
- Checking builds and debugging tooling integrate with `verify_marked_backedges`, `verify_no_unreachable_blocks`, and `verify_edge_list`.

## Risks
- Many routines mutate CFG metadata or shape: backedge flags, reachability flags, fake edges, and optionally block deletion in `post_order_compute`.
- Several algorithms assume all blocks are reachable from entry; `inverted_rev_post_order_compute` explicitly verifies this in checking mode.
- Control dependence skips abnormal edges by design. That is correct for DCE-style reasoning but would be incomplete for clients expecting precise dependence through exceptional control flow.
- The infinite-loop handling is intentionally heuristic in `dfs_find_deadend`; correctness depends on inserting enough fake exits, not on minimality.
- Traversal results depend on predecessor/successor ordering, so clients should not treat exact numbering as stable across CFG rewrites.

## Test/Build Signals
- The file contains multiple internal verifiers and `gcc_assert`/`internal_error` checks, which are strong signs it is exercised in checking builds.
- `timevar_push/pop` around control-dependence construction indicates the pass is measurable and expected to matter in compile-time profiles.
- Comments document special handling for noreturn regions, SCC-compacted RPO, and abnormal-edge exclusions, which are all areas likely covered by GCC regression tests for CFG-sensitive optimizations.
