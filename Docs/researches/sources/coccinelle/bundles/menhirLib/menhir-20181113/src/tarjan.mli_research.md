# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tarjan.mli

## Purpose
This interface exposes Tarjan SCC computation as a graph functor that produces representative lookup and SCC iteration APIs.

## Important APIs/Data Structures
- The input graph contract requires `type node`, `n`, `index`, `successors`, and `iter`.
- The result exposes `representative : node -> node`, `scc : node -> node list`, and `iter : (node -> node list -> unit) -> unit`.
- The comments document a key convention: only representative nodes map to non-empty SCC lists.

## Control Flow
- Interface-only file. The visible behavior is eager SCC computation when the functor is applied, followed by pure query/iteration functions.

## Dependencies
- Generic over any graph satisfying the indexable-node contract.

## Integration Points
- Suitable for compiler analyses that need SCC partitioning without depending on a specific graph implementation.
- The `iter` API is convenient for downstream passes that want component-wise processing.

## Risks
- The graph indexing contract is critical but only documented, not enforced by the type system.
- Consumers must understand that `scc` returns `[]` for non-representatives.

## Test/Build Signals
- The signature is concise and strongly suggests algorithmic utility code meant for reuse across analyses.
