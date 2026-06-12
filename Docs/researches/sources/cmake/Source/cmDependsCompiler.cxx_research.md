# Research: sources/cmake/Source/cmDependsCompiler.cxx

## Purpose
Implements dependency-file ingestion for compilers that emit depfiles themselves. It merges cached internal dependency state with current compiler-generated depfiles and can emit make-consumable and internal dependency files from the merged map.

## Important APIs/Data Structures
- `CheckDependencies(internalDepFile, depFiles, dependencies, isValidPath)`.
- `WriteDependencies(dependencies, makeDepends, internalDepends)`.
- `ClearDependencies(depFiles)`.
- Supports depfile formats `custom`, `msvc`, and `gcc`.
- Uses `cmReadGccDepfile` and `cmDepends::DependencyMap`.

## Control Flow
`CheckDependencies` optionally reads the cached internal file, then iterates the depfile tuple list in groups of four: source, target, format, depfile. If a depfile is newer than the internal cache, it reparses it, normalizes sources/targets, optionally filters paths, and updates the dependency map. `WriteDependencies` serializes the merged map to both makefile syntax and CMake's internal indented format, including phony targets for dependees.

## Dependencies
Depends on `cmGccDepfileReader`, `cmLocalUnixMakefileGenerator3`, `cmGlobalUnixMakefileGenerator3`, `cmSystemTools`, and small `cm` utility algorithms.

## Integration Points
This path is used when dependency discovery comes from compiler output rather than source scanning. It complements `cmDepends` by consuming externally produced depfiles and translating them into the same downstream formats.

## Risks
The `depFiles` vector uses an implicit four-element record layout, so malformed callers can desynchronize the loop. Format-specific normalization is subtle, especially around GCC targets appearing inside the dependency list and optional path filtering callbacks.

## Test/Build Signals
Useful tests should cover all three formats, filtering behavior, newer/older timestamp logic, phony target generation, and missing depfiles. Verbose logging provides a visible incremental-build trace.
