# Research: sources/cmake/Source/cmComputeLinkDepends.cxx

## Purpose
Implements CMake's link-item ordering analysis for one target, configuration, and link language. The file converts direct and transitive link items into a constrained graph, resolves shared-library side dependencies, infers missing legacy dependencies, and produces a final ordered list that `cmComputeLinkInformation` can turn into actual linker arguments.

## Important APIs And Data Structures
`cmComputeLinkDepends::Compute()` is the main entrypoint. `LinkEntry` is the canonical per-item record, carrying the textual item, resolved target, object source, kind, and optional link feature. `EntryList`, `LinkEntryIndex`, `GroupItems`, `EntryConstraintGraph`, `OriginalEntries`, `ObjectEntries`, and `FinalLinkOrder` store the evolving graph and output state. `BFSEntry` and `SharedDepEntry` drive traversal queues. `EntriesProcessing` performs final deduplication, ordering-direction handling, and group expansion. `LinkLibraryFeatureAttributeSet` caches feature attributes such as supported target kinds, override relationships, and deduplication policy.

## Control Flow
Construction captures target context, current configuration, computed link type, debug mode, and `LINK_LIBRARY_OVERRIDE` properties after generator-expression evaluation. `Compute()` then runs a fixed pipeline: add direct link entries, breadth-first follow target or legacy `_LIB_DEPENDS` edges, process queued shared dependencies, infer missing dependencies from repeated adjacency observations, rewrite raw item edges through group nodes, clean and deduplicate the constraint graph, compute strongly connected components, reject cycles involving link groups, topologically schedule entries, and finally pass the ordered indexes through `EntriesProcessing` to produce `FinalLinkEntries`.

`AddLinkEntries()` is the most policy-heavy stage. It recognizes `$<LINK_GROUP:...>` sentinels, enforces feature compatibility and override rules for `$<LINK_LIBRARY:...>`, records direct-order constraints, and builds the evidence sets later used by `InferDependencies()`. `OrderLinkEntries()` then combines SCC topology with the selected `LinkLibrariesStrategy`; minimal reordering preserves direct-entry order as much as possible, while free reordering seeds pending components in topological order.

## Dependencies
The implementation depends on `cmGeneratorTarget`, `cmLinkInterface`, `cmLinkImplementation`, `cmComputeComponentGraph`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmGraphAdjacencyList`, `cmList`, `cmState`, `cmPolicies`, and `cmake` diagnostics. Regex handling via `cmsys::RegularExpression` is used for feature-attribute parsing. STL queues, sets, maps, and vectors back the graph and traversal state.

## Integration Points
This file sits between target metadata and link-line emission. Upstream, it consumes `GetLinkImplementation`, `GetLinkInterface`, target policies `CMP0156` and `CMP0179`, imported-target feature support variables, and target properties such as `LINK_DEPENDS_DEBUG_MODE` and `LINK_LIBRARY_OVERRIDE`. Downstream, `cmComputeLinkInformation` consumes the returned `LinkEntry` sequence and relies on the preserved `Kind`, `Feature`, and object metadata to emit linker flags, path items, and group delimiters correctly.

## Risks
The code mixes policy behavior, generator-expression evaluation, and graph rewriting, so regressions can surface as subtle ordering changes instead of hard failures. Group-feature conflict checks are strict; a duplicated item under incompatible group or library features becomes a fatal error. Legacy `_LIB_DEPENDS` inference is heuristic and can only intersect observed dependency sets, so unusual old-style projects may depend on its exact behavior. SCC repetition count is intentionally approximate for archive cycles and may still be sensitive to linker/platform behavior.

## Test/Build Signals
Build signals are primarily compile-time integration with CMake's graph and target APIs. Runtime signals include fatal diagnostics for malformed feature variables, unsupported imported-target features, impossible override cycles, and group-involved dependency cycles. Debug support is explicit through `CMAKE_LINK_DEPENDS_DEBUG_MODE` or target `LINK_DEPENDS_DEBUG_MODE`, which dump the constraint graph, SCCs, ordered entries, and final link line for troubleshooting.
