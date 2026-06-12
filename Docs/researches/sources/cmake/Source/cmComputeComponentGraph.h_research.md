# Research: sources/cmake/Source/cmComputeComponentGraph.h

## Purpose
Declares `cmComputeComponentGraph`, the SCC-to-DAG transformer for directed graphs represented as adjacency lists.

## Important APIs/Data Structures
- Graph aliases: `NodeList`, `EdgeList`, `Graph`.
- Lifecycle and main API: constructor, destructor, `Compute`.
- Result accessors: `GetComponentGraph`, `GetComponentGraphEdges`, `GetComponents`, `GetComponent`, `GetComponentMap`.
- Internal Tarjan machinery: `TarjanEntry`, `TarjanVisited`, `TarjanComponents`, `TarjanEntries`, `Components`, `TarjanStack`, `TarjanWalkId`, `TarjanIndex`, `Tarjan`, `TarjanVisit`, `TransferEdges`.
- Static sentinel `INVALID_COMPONENT`.

## Control Flow
- The header exposes a two-phase usage model: construct with an input graph, call `Compute`, then query component lists and the condensed component graph.
- Results are stored internally and exposed by const reference, so consumers avoid extra copies once computation is complete.

## Dependencies
- `cmGraphAdjacencyList` for graph representation.
- Standard stack/vector/cstddef support.

## Integration Points
- Suitable for any subsystem that already models dependencies as `cmGraphAdjacencyList`.
- The component map gives both directions of lookup: original node to component and component to original nodes.

## Risks
- The class is stateful across `Compute` calls, so callers should treat one instance as owning one evolving graph analysis result.
- Because accessors expose internal vectors by reference, consumers must not assume stability if `Compute` is called again.

## Test/Build Signals
- API-level tests should validate the basic construct-compute-query lifecycle and sentinel semantics for unassigned components prior to computation.
- Build stability is simple; most value comes from algorithmic correctness tests in the implementation.
