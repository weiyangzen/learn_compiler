# Research: sources/cmake/Source/cmSearchPath.cxx

## Purpose
Implements search-path construction for CMake find commands, including raw paths, environment paths, prefix paths, suffix expansion, and deduplication.

## Important APIs/data structures
The central type is `cmSearchPath`, storing a vector of `PathWithPrefix` and using the owning `cmFindCommon` to access makefile context and shared emitted-path tracking.

## Control flow
`AddPath`, `AddUserPath`, `AddCMakePath`, `AddEnvPath`, `AddCMakePrefixPath`, and `AddEnvPrefixPath` normalize path inputs from different sources. `AddPrefixPaths` expands prefixes into `bin`, `sbin`, `include`, or `lib` locations and injects architecture-specific variants. `AddSuffixes` multiplies the current path set by supplied suffixes while retaining originals. `AddPathInternal` performs final deduplication via `FC->SearchPathsEmitted`.

## Dependencies
Uses `cmFindCommon`, `cmMakefile`, `cmWindowsRegistry`, `cmList`, `cmValue`, `cmSystemTools`, and `cmStringAlgorithms`.

## Integration points
This class is a core helper for find commands that need to combine CMake variables, environment state, registry expansions, prefixes, and suffixes into a consistent search order.

## Risks
Search semantics depend on `cmFindCommon::CMakePathName` and makefile variables like `CMAKE_LIBRARY_ARCHITECTURE`, so behavior varies by caller mode and toolchain settings. Prefix expansion can generate many derived paths, and deduplication relies on exact normalized string identity.

## Test/build signals
The architecture-specific and `stripBin` branches are the clearest local signals for targeted tests, especially around include/lib prefix expansion and duplicate suppression.
