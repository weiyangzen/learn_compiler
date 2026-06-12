# Research: sources/cmake/Source/cmInstallRuntimeDependencySet.h

## Purpose
Declares the container and item abstractions used to track runtime dependency seeds for installation-time dependency harvesting.

## Important APIs/Data Structures
- `cmInstallRuntimeDependencySet` owns named vectors of `Item` objects for executables, libraries, modules, and an optional bundle executable.
- `Item` is an abstract base with `GetItemPath` and optional `AddPostExcludeFiles`.
- Nested concrete adapters: `TargetItem` and `ImportedTargetItem`.
- Convenience overloads accept either `cmInstallTargetGenerator*` or `cmInstallImportedRuntimeArtifactsGenerator*`.
- `TargetDepends` caches transitive dependency closures keyed by `cmGeneratorTarget const*`.

## Control Flow
The header exposes a mutating builder-style API: callers add seed artifacts, inspect stored collections, and later generators walk the collected items to produce `file(GET_RUNTIME_DEPENDENCIES)` inputs and exclusions.

## Dependencies
Depends on `cm::memory`, `cm::string_view`, standard containers, and forward declarations for target/install-generator types.

## Integration Points
This is the shared state object passed between install command parsing, imported-runtime-artifact generation, and runtime dependency harvest/install generators.

## Risks
The API mixes ownership (`unique_ptr<Item>`) with raw-pointer accessors such as `GetBundleExecutable`, so lifetime assumptions matter. The internal dependency-closure cache also means mutation order and reuse must remain disciplined.

## Test/Build Signals
Compile-time signal is moderate because several generators depend on the nested types. Functional tests should cover add/inspect behavior and closure-driven exclusion semantics.
