# Research: sources/cmake/Source/cmComputeComponentGraph.cxx

## Purpose
Implements strongly connected component analysis for a directed graph and produces the corresponding component DAG. It uses Tarjan’s algorithm, adapted so discovered components are emitted in topological order.

## Important APIs/Data Structures
- `Compute`, `Tarjan`, `TarjanVisit`, `TransferEdges`.
- Static sentinel `INVALID_COMPONENT`.
- Internal vectors: `TarjanVisited`, `TarjanComponents`, `TarjanEntries`, `Components`.
- `TarjanEntry` contains `Root` and `VisitIndex`.
- `TarjanStack` tracks the current DFS stack.
- Graph types come from `cmGraphAdjacencyList`, with nodes represented by indices and edges carrying strength/cross/backtrace metadata.

## Control Flow
- `Compute` runs SCC discovery via `Tarjan`, resizes the component graph to match the number of discovered components, and then maps inter-component edges with `TransferEdges`.
- `Tarjan` initializes all bookkeeping arrays, then starts a fresh DFS walk from every unvisited node. It uses `TarjanWalkId` to distinguish nodes visited in previous disconnected walks.
- `TarjanVisit` marks the node as visited, initializes its root to itself, assigns a monotonic visit index, and pushes it on the stack.
- For each outgoing edge, the algorithm skips nodes reached by previous DFS walks, recursively visits unvisited nodes, and updates the current node’s root if an unassigned descendant reaches an earlier root.
- When a node remains its own root after exploring successors, the code pops the entire SCC from the stack, assigns every member to the new component index, stores the component membership list, and sorts members for readability.
- `TransferEdges` scans every original edge and recreates only inter-component edges in the component graph, preserving edge metadata and multiplicity rather than deduplicating.

## Dependencies
- `cmGraphAdjacencyList` graph primitives and edge metadata accessors.
- Standard algorithms, assertions, stack/vector support, and `std::numeric_limits`.

## Integration Points
- Used wherever CMake needs SCC condensation of a dependency graph, such as ordering/link analysis components.
- Preserves original edge annotations when projecting to the component graph, allowing downstream consumers to reason about edge strength or provenance.

## Risks
- The implementation intentionally preserves duplicate inter-component edges, so downstream consumers must tolerate multiplicity.
- Recursive DFS can stress stack depth on very large graphs.
- Correctness depends on the `TarjanWalkId` distinction for disconnected walks; modifications here are easy to get subtly wrong.

## Test/Build Signals
- Good regression tests include self-loops, disconnected subgraphs, cycles of varying sizes, duplicate edges, and verification that component order is usable as a DAG topological order.
- Build coupling is low; correctness issues manifest as wrong dependency condensation results rather than compile failures.
