# Research: sources/gcc/gcc/m2/gm2-compiler/M2Graph.def

## Purpose
This module maintains a module-dependency graph and can return a sorted traversal order.

## Important APIs/Data Structures
`Graph` is opaque. The API consists of `InitGraph`, `KillGraph`, `AddDependent(graph; moduleSym, dependSym)`, and `SortGraph(g, topModule): List`. The returned sorted form uses `Lists.List`.

## Control Flow
Callers create a graph, add dependency edges of the form `moduleSym <- dependSym`, then request a sorted list rooted or influenced by `topModule`, and finally destroy the graph.

## Dependencies
It imports `Lists.List`, which is the published representation of the sorted result.

## Integration Points
This module naturally fits module import ordering, batch compilation scheduling, and any pass that needs a dependency-respecting traversal of module symbols.

## Risks
Graph sorting brings the usual cycle-handling risk, though the interface does not state how cycles are reported or broken. The directionality comment on `AddDependent` also matters; reversing it would silently invert ordering semantics.

## Test/Build Signals
Useful signals are stable topological order for acyclic inputs and predictable behavior when cycles exist. Build regressions are likely minor; behavioral regressions would show up as misordered module processing.
