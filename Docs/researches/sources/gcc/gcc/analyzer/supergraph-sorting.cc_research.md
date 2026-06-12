# Research: sources/gcc/gcc/analyzer/supergraph-sorting.cc

## Purpose
`supergraph-sorting.cc` reorders supernodes into a more analysis- and debug-friendly sequence. It computes an ordering that prefers basic-block order while trying to place nodes only after their predecessors, then rewrites node IDs to match that order.

## Important APIs/Data Structures
- `supergraph::reorder_nodes_and_ids`: applies a full ordering vector to `m_nodes` and rewrites `supernode::m_id`.
- Helper `set_contains_p`: C++17-compatible `std::set` membership utility.
- Anonymous `sorting_worklist`:
  - `fibonacci_heap<key_t, supernode> m_queue`
  - `std::set<supernode *> m_set_of_ordered_nodes`
  - `std::set<supernode *> m_set_of_queued_nodes`
- `key_t`: ordering key comparing first by `basic_block` index, then by existing node ID.
- `get_node_ordering`: computes per-function order starting from each function entry node.

## Control Flow
- `supergraph::sort_nodes` runs under `TV_ANALYZER_SUPERGRAPH_SORTING`, computes an ordering via `get_node_ordering`, then applies it with `reorder_nodes_and_ids`.
- `get_node_ordering` iterates all functions with GIMPLE bodies. For each function it seeds a fresh `sorting_worklist` with the entry supernode and repeatedly:
  - extracts a preferred next node with `take_next`;
  - appends it to the final ordering;
  - enqueues unseen successors.
- `sorting_worklist::take_next` first tries to find the minimum-key queued node whose predecessors are all already ordered. Rejected nodes are temporarily removed and then reinserted.
- If no queued node satisfies the predecessor condition, the pass falls back to the minimum-key node anyway, ensuring progress even in cycles.
- `reorder_nodes_and_ids` rebuilds `m_nodes` in the new order, logs old-to-new ID changes, and resets `m_next_snode_id`.

## Dependencies
- Includes `analyzer/common.h`, `cgraph.h`, `alloc-pool.h`, `fibonacci_heap.h`, `timevar.h`, `analyzer/supergraph.h`, and `analyzer/analyzer-logging.h`.
- Relies on stable supergraph internals such as `m_nodes`, `m_id`, `m_bb`, `m_preds`, and `m_succs`.
- Uses GCC function iteration macros (`FOR_EACH_FUNCTION_WITH_GIMPLE_BODY`).

## Integration Points
- Intended as a post-construction/post-simplification normalization step so node IDs, dumps, and later worklists see a predictable order.
- The bitmap-based worklist in `supergraph-manipulation.h` depends on node IDs being stable during a pass, so sorting must not run concurrently with passes using those IDs for membership.
- Dot dumps and logs become easier to read because node numbering is re-clustered around CFG/basic-block order rather than pure creation order.

## Risks
- Rewriting `m_id` mutates a widely used identifier; any cached external mapping keyed by old IDs would become stale.
- The algorithm is heuristic rather than a full topological sort. Cycles or cross edges can still force non-predecessor-respecting placements.
- `m_snode_by_id` is not updated here, so code that assumes it remains aligned with rewritten IDs would need to be checked elsewhere in the analyzer.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Timed under `TV_ANALYZER_SUPERGRAPH_SORTING`.
- No file-local tests; correctness signals come from deterministic logs, sane node numbering, and downstream passes continuing to use rewritten IDs successfully.
