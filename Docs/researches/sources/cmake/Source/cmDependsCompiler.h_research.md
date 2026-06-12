# Research: sources/cmake/Source/cmDependsCompiler.h

## Purpose
Declares a helper responsible for reading compiler-produced depfiles and emitting normalized dependency outputs for Makefile generators.

## Important APIs/Data Structures
- `CheckDependencies(...)` compares depfiles against the cached internal dependency file and updates a `cmDepends::DependencyMap`.
- `WriteDependencies(...)` serializes the final dependency map.
- `ClearDependencies(...)` removes underlying compiler depfiles.
- Stores `Verbose` and `LocalGenerator`.

## Control Flow
The API is split into three phases: read/merge current depfile data, write make/internal outputs, and clear stale compiler depfiles when regeneration is needed.

## Dependencies
Depends on `cmDepends.h` for `DependencyMap`, forward declares `cmLocalUnixMakefileGenerator3`, and uses a callback to filter invalid paths.

## Integration Points
This helper is separate from `cmDepends` inheritance because it manages depfiles emitted by compilers instead of rescanning source text directly.

## Risks
Correctness depends on callers passing the expected depfile tuple structure and a valid local generator. The callback-based filtering interface is flexible but pushes semantic responsibility out to the caller.

## Test/Build Signals
Header-level signals are straightforward. Runtime tests should validate that depfile updates, serialization, and cleanup all cooperate with the Makefile generator state.
