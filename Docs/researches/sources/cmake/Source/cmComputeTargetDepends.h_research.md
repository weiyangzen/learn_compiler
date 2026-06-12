# Research: sources/cmake/Source/cmComputeTargetDepends.h

## Purpose
Declares the global target-dependency analysis object used during generation to compute safe direct build dependencies across all targets.

## Important APIs And Data Structures
The public surface is small: construct with a `cmGlobalGenerator*`, call `Compute()`, query `GetTargets()`, and ask `GetTargetDirectDepends()` for the final direct dependency set of one target. `TargetSideEffects` is the key private data structure, recording transitive custom-command side effects and language-specific side effects. The graph aliases and `InitialGraph`/`IntermediateGraph`/`FinalGraph` members show that the implementation performs multiple graph transformations rather than a single traversal.

## Control Flow
The declaration outlines the implementation pipeline clearly: collect targets, collect dependencies, collect side effects, build an intermediate graph, optimize weak link dependencies, validate SCCs, and compute final dependencies. `IntraComponent()` and `ComputeFinalDepends()` indicate that SCC linearization is part of the class's core responsibility, not delegated entirely to `cmComputeComponentGraph`.

## Dependencies
The header depends on `cmGraphAdjacencyList` and forward declarations for generator targets, link items, source files, backtraces, the global generator, and `cmComputeComponentGraph`. STL maps, sets, vectors, and size types provide the storage layer.

## Integration Points
This class is a global-generation service. It integrates with generator targets, link items, source-file object-library ownership, and the component-graph helper. The final dependency edges it computes are consumed through `GetTargetDirectDepends()` by later generation logic.

## Risks
The class stores several correlated vectors keyed by target index, so ordering and completeness of `CollectTargets()` are critical invariants. Because `GetTargetDirectDepends()` assumes every queried target is already indexed, callers must only use it after a successful `Compute()`.

## Test/Build Signals
Type-level separation between initial/intermediate/final graphs suggests tests can target each phase indirectly through debug output or dependency queries. Any signature mismatch with generator-target or graph APIs would surface at compile time.
