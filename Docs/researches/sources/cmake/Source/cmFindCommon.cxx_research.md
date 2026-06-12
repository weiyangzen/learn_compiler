# Research: sources/cmake/Source/cmFindCommon.cxx

## Purpose
This file implements the foundational path-policy machinery for all `find_*` commands: default search toggles, root-path rerooting, ignore-list filtering, suffix management, Apple framework/app-bundle policy, registry-view defaults, and debug/configure-log scaffolding.

## Important APIs/Data Structures
- The constructor initializes all search-mode flags, path-group labels, Apple defaults, and the registry-view default with policy `CMP0134`.
- `InitializeSearchPathGroups` creates the ordered labeled buckets that later feed `SearchPaths`.
- `SelectDefaultRootPathMode`, `SelectDefaultMacMode`, and `SelectDefaultSearchModes` read CMake variables and policies into runtime flags.
- `RerootPaths` prepends `CMAKE_FIND_ROOT_PATH`, `CMAKE_SYSROOT*`, and related roots to candidate prefixes, optionally keeping unrooted paths too.
- `GetIgnoredPaths`, `GetIgnoredPrefixPaths`, `CheckCommonArgument`, `AddPathSuffix`, and `ComputeFinalPaths` implement the common path-preparation pipeline.
- `cmFindCommonDebugState` manages whether progress is tracked, and emits configure-log search context and debug messages.

## Control Flow
Initialization creates a fixed bucket order. Later, commands parse common arguments into boolean flags and suffix lists, compute search-path buckets in derived code, then `ComputeFinalPaths` filters ignored paths/prefixes, extracts paths from each bucket in order, reroots them if needed, and appends trailing slashes. Debug-state logic separately decides whether to log events based on explicit debug mode or implicit state transitions between prior and current find results.

## Dependencies
The file depends on `cmMakefile`, `cmExecutionStatus`, `cmSearchPath`, `cmSystemTools`, `cmPolicies`, `cmConfigureLog`, and the active `cmake` instance. It also uses `cmList` to decode CMake path-list variables.

## Integration Points
`cmFindBase` inherits this logic directly, and every concrete `find_*` command ultimately consumes the search-path order and debug behavior established here. The configure-log writer also integrates with `cmake`'s global logging infrastructure.

## Risks
Search semantics are highly environment- and policy-sensitive. `RerootPaths` has to avoid double-rooting paths already inside sysroots or staging prefixes, and the install-prefix removal/addition dance happens in derived code on top of this base logic. Mistakes in ignore-path handling or path-group ordering would affect all `find_*` commands. The non-bootstrap debug/logging path is another separate maintenance branch.

## Test/Build Signals
Expected coverage includes root-path mode behavior, Apple framework/app-bundle defaults, ignore-path filtering, suffix normalization, `NO_*` common arguments, and configure-log emission rules. Build sensitivity includes `_WIN32` registry-view setup and `CMAKE_BOOTSTRAP` logging exclusions.
