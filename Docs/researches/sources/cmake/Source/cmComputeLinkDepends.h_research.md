# Research: sources/cmake/Source/cmComputeLinkDepends.h

## Purpose
Declares the internal interface and state for per-target link dependency computation. It defines the public `Compute()` contract, the `LinkEntry` model returned to later link-line formatting code, and the private graph, queue, and ordering structures used by the implementation file.

## Important APIs And Data Structures
The main API is `cmComputeLinkDepends(cmGeneratorTarget const*, std::string, std::string, LinkLibrariesStrategy)` plus `EntryVector const& Compute()`. `LinkLibrariesStrategy` exposes the two ordering modes, `REORDER_MINIMALLY` and `REORDER_FREELY`. `LinkEntry` is the central data structure and distinguishes `Library`, `Object`, `SharedDep`, `Flag`, and `Group` items while preserving target pointers, external object provenance, and active link feature names.

Private structures document the implementation shape: `BFSEntry` and `SharedDepEntry` drive traversal queues, `DependSet` and `DependSetList` hold inferred dependency candidates, `PendingComponent` tracks SCC re-emission during final ordering, and the graph aliases (`NodeList`, `EdgeList`, `Graph`) reveal that ordering is modeled as an adjacency-list problem.

## Control Flow
The header lays out a pipeline-oriented design. Direct-link collection, queue following, shared-dependency handling, inference, group dependency rewriting, graph cleanup, cycle checking, SCC ordering, and final emission are all separate methods. That decomposition matters because downstream code can assume `Compute()` returns already-ordered entries rather than a raw dependency graph.

## Dependencies
The declaration depends on `cmGraphAdjacencyList`, `cmLinkItem`, `cmListFileCache`, `cmTargetLinkLibraryType`, and forward declarations for generator, makefile, target, and source-file types. `cm::optional` is used to express optional group or depender indexes.

## Integration Points
`cmComputeLinkInformation` includes this header and reuses `LinkEntry` as its input type. The class also integrates with generator-target link interfaces, legacy link dependency variables, and the generic component-graph utility through members declared here. The feature field on `LinkEntry` is the bridge to `$<LINK_LIBRARY:...>` and `$<LINK_GROUP:...>` semantics handled later during formatting.

## Risks
The header exposes a large amount of mutable internal state, which means implementation changes must maintain tight invariants across queues, graph indexes, and parallel vectors. Index-based coupling between `EntryList`, `InferredDependSets`, and `EntryConstraintGraph` is efficient but easy to break if initialization order changes.

## Test/Build Signals
The file itself carries no direct tests, but it defines the compile-time surface used by `cmComputeLinkInformation`. Any signature or enum drift here would break that consumer quickly at build time. The presence of explicit debug-display methods is also a signal that runtime graph validation is expected during troubleshooting.
