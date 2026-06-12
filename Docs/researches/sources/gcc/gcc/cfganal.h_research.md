# Research: sources/gcc/gcc/cfganal.h

## Purpose
`cfganal.h` is the public analysis interface for GCC's control-flow graph utilities. It exposes traversal, reachability, edge indexing, dominance-frontier, iterated-dominance-frontier, and small CFG helper APIs that later RTL and tree passes rely on without committing to the internal traversal implementations in `cfganal.cc`.

## Important APIs/Data Structures
- `struct edge_list`: compact edge-index table with `num_edges` and `index_to_edge`. It gives clients a dense edge numbering for matrix-like analyses that would otherwise waste memory on sparse CFGs.
- `class control_dependences`: computes and owns a mapping from basic blocks to the edge indexes they are control-dependent on. Internal storage uses `vec<bitmap_head>`, an edge list encoded as `vec<std::pair<int, int>>`, and a `bitmap_obstack` for bitmap allocation locality.
- Backedge and reachability APIs: `mark_dfs_back_edges`, `verify_marked_backedges`, `find_unreachable_blocks`, `verify_no_unreachable_blocks`.
- Edge-list and lookup APIs: `create_edge_list`, `free_edge_list`, `print_edge_list`, `verify_edge_list`, `find_edge`, `find_edge_index`.
- Exit/fake-edge maintenance: `remove_fake_edges`, `remove_fake_exit_edges`, `add_noreturn_fake_exit_edges`, `connect_infinite_loops_to_exit`.
- Traversal/order APIs: `post_order_compute`, `inverted_rev_post_order_compute`, `pre_and_rev_post_order_compute_fn`, `pre_and_rev_post_order_compute`, `rev_post_order_and_mark_dfs_back_seme`, `dfs_enumerate_from`.
- Dominance/dataflow helpers: `compute_dominance_frontiers`, `compute_idf`, bitmap set combiners over preds/succs.
- Structural CFG helpers: `single_pred_before_succ_order`, `single_incoming_edge_ignoring_loop_edges`, `single_pred_edge_ignoring_loop_edges`.

## Control Flow
The header itself has no executable logic, but its organization shows three major analysis flows:
- DFS-based graph classification and ordering.
- CFG normalization around fake exit edges so analyses can reason about functions with noreturn blocks or infinite loops.
- Dominance- and edge-centric queries layered on top of already-built CFG and dominator state.

The `control_dependences` API implies a construction-time analysis object rather than a pure static helper. Users construct it after post-dominator information exists, query dependencies, then discard it.

## Dependencies
- GCC core CFG types: `basic_block`, `edge`, `function`.
- GCC bitmap/sbitmap/vector infrastructure through referenced signatures.
- Dominator framework through `compute_dominance_frontiers`, `compute_idf`, and the control-dependence object’s reliance on post-dominators.
- The current-function global (`cfun`) is implicitly part of several zero-argument declarations.

## Integration Points
- CFG builders and cleaners call these utilities after mutating graph shape.
- DCE, loop analysis, threading, and SSA-related passes consume edge lists, RPO/preorder, control dependence, and IDF/frontier helpers.
- Verification hooks (`verify_marked_backedges`, `verify_no_unreachable_blocks`, `verify_edge_list`) support checking builds and internal debugging.

## Risks
- Many interfaces implicitly depend on `cfun` and on CFG invariants already being current; stale edge flags, stale dominators, or unreachable blocks can invalidate results.
- `edge_list` is manually managed memory rather than a safer container, so callers must pair `create_edge_list` with `free_edge_list`.
- Functions that optionally delete unreachable blocks or add fake exits can change CFG shape as a side effect, which is easy for callers to under-account for.
- Several helpers are analysis-order sensitive: using control dependence or IDF before dominator/post-dominator state is valid would mislead downstream passes.

## Test/Build Signals
- The header exports explicit verification APIs, indicating GCC expects internal consistency checks in checking builds.
- Presence of both function-specific and `cfun`-implicit overloads suggests mixed usage in passes and utilities; build errors would surface quickly if CFG core type signatures change.
- The broad API surface and inclusion guards indicate this header is a stable dependency point for multiple passes, so interface churn has high rebuild impact.
