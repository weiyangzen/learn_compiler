# Research: sources/cmake/Source/cmGraphAdjacencyList.h

## Purpose
Provides a compact, header-only representation for directed dependency graphs inside CMake. The file defines edge and adjacency-list container types that let other subsystems store target/module/file relationships together with strength and provenance metadata.

## Important APIs/Data Structures
- `cmGraphEdge`:
  - Stores destination vertex index (`Dest`).
  - Stores two booleans: `Strong` and `Cross`.
  - Stores `cmListFileBacktrace Backtrace`, preserving where the edge originated in user CMake code.
  - Exposes `operator size_t()` so callers that only need the destination can treat an edge like an index.
  - Accessors `IsStrong()`, `IsCross()`, and `GetBacktrace()`.
- Container typedef-like structs:
  - `cmGraphEdgeList : std::vector<cmGraphEdge>`
  - `cmGraphNodeList : std::vector<size_t>`
  - `cmGraphAdjacencyList : std::vector<cmGraphEdgeList>`

## Control Flow
There is no active algorithm in this header. Control flow is external: other code constructs `cmGraphEdge` instances, pushes them into `cmGraphEdgeList`s, and indexes `cmGraphAdjacencyList` by source vertex. The implicit conversion operator is an important part of that external flow because algorithms can choose to ignore edge metadata when only traversal topology matters.

## Dependencies
- Uses `cmListFileBacktrace` from `cmListFileCache.h`, which ties graph edges back to parsed CMake script locations.
- Relies only on standard library containers and move support otherwise.

## Integration Points
- Suitable for any CMake graph walk that needs both adjacency and diagnostics, especially dependency diagnostics where the edge source location matters.
- The `Strong` and `Cross` flags imply integration with algorithms that distinguish dependency semantics, such as direct vs weaker relationships or same-component vs cross-component edges.
- Because the graph is index-based, the header assumes some companion structure elsewhere maps vertex ids to richer node objects.

## Risks
- `operator size_t()` improves ergonomics but can hide accidental loss of edge metadata if algorithms silently treat edges as plain indices.
- `Strong` and `Cross` are semantic booleans without self-describing types, so misuse is possible unless callers already know the contract.
- The containers add no validation; out-of-range destinations or inconsistent backtraces must be prevented by callers.

## Test/Build Signals
- The file is simple enough that compile-time use and algorithm tests are the main signal: preserving edge flags and backtraces through graph construction/traversal is the important behavior.
- Because it is header-only and container-based, API stability matters more than standalone build behavior.
