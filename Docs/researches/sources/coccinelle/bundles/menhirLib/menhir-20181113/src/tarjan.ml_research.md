# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tarjan.ml

## Purpose
This module implements Tarjan's linear-time algorithm for strongly connected components as a functor over an indexed graph interface.

## Important APIs/Data Structures
- `Run(G)` is parameterized by a graph that provides `type node`, `n`, `index`, `successors`, and `iter`.
- Internal `data` records store `stacked`, `number`, `low`, `representative`, and `scc` for each node.
- A global `table : data option array` maps node indices to metadata, and `scc_stack` holds the active DFS path.
- Public results are `representative`, `scc`, and `iter` over SCC representatives and member lists.

## Control Flow
- Functor application allocates the metadata table, initializes one `data` record per node, and then immediately runs the DFS over every unvisited root.
- `mark` assigns monotonically increasing discovery numbers and seeds each node's `low` value.
- `walk` explores successors depth-first, updating `low` on tree edges and on back/transverse edges that still point into the active SCC stack.
- When `dx.low = dx.number`, `walk` pops a full SCC from `scc_stack`, records `x` as representative, and stores the SCC members on the representative's `scc` field.

## Dependencies
- Uses only the graph interface plus standard `Array`, `Stack`, `List`, and assertions.
- The algorithm is otherwise self-contained and reusable.

## Integration Points
- This is a general graph-analysis utility suitable for grammar dependency graphs, nullable cycles, or other SCC-oriented compiler analyses.
- The interface choice of returning representative nodes and SCC member lists matches how compiler passes often need both partition identity and grouped iteration.

## Risks
- The implementation assumes `G.index` is total, unique, and in the range `0 .. n-1`; violating that contract breaks array indexing.
- The algorithm runs at functor application time, so expensive graphs incur work up front and any malformed graph causes failure during initialization.
- SCC membership is stored only on representatives; non-representatives intentionally map to `[]`, which callers must understand.

## Test/Build Signals
- The file contains explanatory comments matching the textbook Tarjan algorithm and several sanity assertions during result iteration.
- Complexity claims and the single-pass DFS structure indicate this is intended as a dependable utility rather than an experimental implementation.
