# Research: sources/cmake/Source/cmComputeTargetDepends.cxx

## Purpose
Computes the global target dependency graph used during generation and rewrites it into a safe acyclic form for build ordering. The implementation allows cycles only among static libraries, preserves strong utility dependencies, and optionally reduces weak link dependencies when side effects are irrelevant.

## Important APIs And Data Structures
`cmComputeTargetDepends::Compute()` is the entrypoint. Core state includes `Targets`, `TargetIndex`, `InitialGraph`, `IntermediateGraph`, `FinalGraph`, `SideEffects`, `ComponentHead`, and `ComponentTail`. `TargetSideEffects` stores transitive custom-command and per-language compile side effects used by dependency optimization. Graph edges carry strong/weak and cross information plus backtraces, which `GetTargetDirectDepends()` forwards into `cmTargetDependSet`.

## Control Flow
`Compute()` runs in four phases: collect all generator targets, collect direct target/object/interface/utility dependencies into `InitialGraph`, compute side effects and optionally shrink weak edges into an `IntermediateGraph`, then form SCCs and linearize components into `FinalGraph`. `CollectTargetDepends()` unions dependencies across all generator configurations because generated buildsystems cannot encode config-specific target dependencies. `AddInterfaceDepends()` recursively follows link interfaces, while `AddObjectDepends()` resolves object-library ownership and enforces that only executables and libraries may reference target objects.

After SCC computation, `CheckComponents()` rejects nontrivial components unless they are all static libraries or global no-cycle mode is disabled. `ComputeFinalDepends()` linearizes each component, preserving strong intra-component edges, and then reconnects inter-component edges from each component tail to each dependee component head to maintain safe reachability.

## Dependencies
This file depends on `cmComputeComponentGraph`, `cmGeneratorTarget`, `cmGlobalGenerator`, `cmLinkImplementation`, `cmLinkInterface`, `cmSourceFile`, `cmTargetDepend`, `cmState`, `cmSystemTools`, and `cmake` diagnostics. The graph abstraction comes from `cmGraphAdjacencyList`.

## Integration Points
It is a generation-time global analysis pass driven from the global generator. It consumes target-level link implementations, utility dependencies, side-effect metadata, and global properties `GLOBAL_DEPENDS_DEBUG_MODE` and `GLOBAL_DEPENDS_NO_CYCLES`. The final graph is later queried through `GetTargetDirectDepends()` when generators need each target's direct build dependencies.

## Risks
The file intentionally erases configuration specificity by taking the union across configs; that is necessary for generator compatibility but can over-approximate dependencies. Weak-edge optimization depends on accurate side-effect propagation, so missing side-effect metadata could under-constrain the build graph. Strong edges inside static-library SCCs are fatal because they cannot be broken safely, making `add_dependencies()` usage inside cycles especially sensitive.

## Test/Build Signals
Debug output is built in for the initial, intermediate, and final graphs plus SCC listings and side-effect dumps. Fatal errors are emitted for missing utility targets, illegal target-object usage, forbidden cycles, and non-static members inside nontrivial SCCs. Successful compilation also implies consistent edge/backtrace integration with `cmTargetDependSet` and the component-graph utility.
