# Research: sources/gcc/gcc/analyzer/reachability.h

## Purpose
`reachability.h` defines a small generic helper for computing reverse reachability in a digraph: the set of nodes that can reach a given target node.

## Important APIs/data structures
- `template <typename GraphTraits> class reachability`.
- Expected trait members:
  - `graph_t`, `node_t`, `edge_t`,
  - graph nodes stored in `graph.m_nodes`,
  - predecessor edges in `node_t::m_preds`,
  - stable node indices in `node_t::m_index`.
- Internal storage: `auto_sbitmap m_indices`.

## Control flow
- Construction performs a reverse graph walk:
  1. clear the bitmap,
  2. seed the worklist with the target node,
  3. repeatedly pop a node and visit all predecessors,
  4. mark each newly discovered predecessor in the bitmap.
- `reachable_from_p` is then a constant-time bitmap query.

## Dependencies
- Relies on GCC bitmap/vector infrastructure and on the graph traits contract supplied by the caller.
- The file is analyzer-scoped but marked with a TODO to move to generic GCC support.

## Integration points
- Useful wherever analyzer graph code needs fast “can reach target” checks over an already-built digraph.
- Because it is trait-based, it can be reused across different graph representations that expose the expected fields.

## Risks
- The template assumes specific field names (`m_nodes`, `m_preds`, `m_src`, `m_index`) rather than a more abstract trait API, so it is generic only within GCC's graph conventions.
- There are no guards for null target nodes or invalid indices.

## Test/build signals
- The file explicitly notes missing selftests with a TODO.
- Header-only implementation keeps usage simple but leaves correctness dependent on consumers and external testing.
