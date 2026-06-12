# Research: sources/cmake/Source/cmInstallFileSetGenerator.cxx

## Purpose
Implements installation of target file sets, especially public header-style file sets and other interface-visible file collections.

## Important APIs/Data Structures
- Constructor stores target name, file set name, destination, permissions, and optional flag, and always enables per-config actions.
- `Compute` resolves the generator target, looks up the named `cmGeneratorFileSet`, and checks whether it is listed in the target’s interface file-set property.
- `DestinationContext` returns both the resolved destination and whether generator-expression evaluation saw a context-sensitive condition.
- `CalculateFilesPerDir` returns a map of relative subdirectory to files for a given configuration.

## Control Flow
At compute time the generator resolves the target, fetches the requested file set, rejects private/non-interface file sets by nulling `FileSet`, defaults header-set destinations to `CMAKE_INSTALL_INCLUDEDIR` when absent, and emits a fatal error if no destination can be determined. Per-config generation skips null file sets, computes the directory-to-files map, appends any relative subdirectory suffix to the resolved destination, and emits one install rule per directory bucket.

## Dependencies
Depends on `cmGeneratorTarget`, `cmGeneratorFileSet`, `cmFileSetMetadata`, `cmGenExContext`, `cmInstallDirs`, `cmTarget`, `cmGlobalGenerator`, `cmLocalGenerator`, and `cmMessageType`.

## Integration Points
Created from `install(TARGETS ... FILE_SET ...)` parsing. It also exposes destination helpers used by export generators that need file-set metadata.

## Risks
Private file sets are silently ignored rather than diagnosed, which matches current intent but can hide user expectations. Destination evaluation is target-context-sensitive and can vary by config or generator-expression conditions.

## Test/Build Signals
Good tests include public vs. private file sets, implicit include-dir destinations for header sets, config-sensitive destinations, and correct grouping of files by relative subdirectory.
