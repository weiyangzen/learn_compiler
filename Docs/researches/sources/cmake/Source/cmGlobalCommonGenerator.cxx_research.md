# Research: sources/cmake/Source/cmGlobalCommonGenerator.cxx

## Purpose
Implements shared global-generator utilities used by common build backends such as Makefile- and Ninja-like generators. The file focuses on directory-level target aggregation, cache-editor command selection, and cleanup of stale clang-tidy export-fixes files.

## Important APIs/data structures
- `ComputeDirectoryTargets()`: builds a map from binary directory path to `DirectoryTarget` metadata.
- `IsExcludedFromAllInConfig(...)`: interprets exclusion state differently for single-config vs multi-config generators.
- `GetEditCacheCommand()`: chooses the command used by the `edit_cache` target.
- `RemoveUnknownClangTidyExportFixesFiles()`: deletes stale `.yaml` export-fixes files that are no longer known outputs.
- `DirectoryTarget` structure from the header: carries one local generator, direct targets, and child directories.

## Control flow
`ComputeDirectoryTargets()` walks every local generator, identifies its current binary directory, and captures two dependency layers:
- direct non-global targets that participate in the build system,
- child directories that should feed directory-level rules.

For each target, it evaluates the `EXCLUDE_FROM_ALL` property through a `cmGeneratorExpressionInterpreter` for every configuration. Targets excluded in some or all configs are recorded per-config; targets explicitly un-excluded cause dependency propagation upward through parent buildsystem directories so intermediate directory-level rules still depend on them.

`GetEditCacheCommand()` chooses `cmake-gui` when an extra IDE generator is active, otherwise prefers an existing `CMAKE_EDIT_COMMAND` cache entry, then a curses UI if direct console interaction is supported, and finally falls back to the GUI. It persists the chosen path back into the cache as an internal entry.

`RemoveUnknownClangTidyExportFixesFiles()` recursively scans known export-fixes directories for `.yaml` files and deletes any file not present in the tracked known-file set, using `SameFile` to tolerate aliasing.

## Dependencies
- Global/local generator model: `cmGlobalGenerator`, `cmLocalCommonGenerator`, `cmLocalGenerator`.
- Target and expression evaluation: `cmGeneratorTarget`, `cmGeneratorExpressionInterpreter`, `cmStateSnapshot`, `cmStateDirectory`.
- Filesystem support: `cmsys::Glob`, `cmSystemTools`.
- CMake driver state: `cmake`, cache definitions, extra-generator state.

## Integration points
- Backends that need directory-level phony rules call `ComputeDirectoryTargets()`.
- The `edit_cache` target in common generators relies on `GetEditCacheCommand()`.
- Clang-tidy integration adds directories/files through the header’s setter methods and then depends on `RemoveUnknownClangTidyExportFixesFiles()` during final generation cleanup.

## Risks
- The `EXCLUDE_FROM_ALL` handling is configuration-sensitive and depends on generator-expression evaluation; subtle property changes can alter directory dependencies in non-obvious ways.
- Cleanup of export-fixes files is destructive by design. Incorrect tracking of known files could remove outputs unexpectedly.
- The directory-target computation assumes local generator snapshots and parent/child relationships remain consistent for the whole generation pass.

## Test/build signals
Useful signals include correct `all`-style directory dependencies in nested trees, correct exclusion behavior across configs, stable `edit_cache` target selection in console vs IDE generators, and removal of stale clang-tidy export-fixes YAML files without touching current outputs.
