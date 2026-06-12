# Research: sources/cmake/Source/cmFindCommon.h

## Purpose
`cmFindCommon` declares the shared low-level path and debug infrastructure for the family of CMake `find_*` commands.

## Important APIs/Data Structures
- It defines `PathGroup` and `PathLabel` wrappers around `cmPathLabel`, along with canonical labels such as `PackageRoot`, `CMake`, `Hints`, and `CMakeSystem`.
- `RootPathMode` expresses whether sysroot/root-path rewriting is disabled, required, or combined with unrooted paths.
- Shared mutable state includes user hint/guess arguments, search-path suffixes, labeled-path maps, flattened `SearchPaths`, and framework/app-bundle policy flags.
- `cmFindCommonDebugState` defines the abstract reporting contract used by derived debug-state classes.

## Control Flow
The header encodes a standard preparation pipeline: initialize path groups, parse common arguments, compute default modes, reroot and filter paths, then emit debug information if requested. Derived classes are responsible for populating labeled paths and implementing `IsFound`/`IsDefined`.

## Dependencies
The file depends on `cmSearchPath`, `cmPathLabel`, `cmWindowsRegistry`, and forward declarations of `cmConfigureLog`, `cmExecutionStatus`, and `cmMakefile`.

## Integration Points
`cmFindBase` derives directly from this class, and any further `find_*` subclass inherits its search-path state and debug behavior. `cmSearchPath` is marked as a friend, indicating tight coupling between path-bucket storage and extraction logic.

## Risks
Because this is the shared base for many find commands, even small interface changes can ripple widely. The class also exposes many booleans rather than stronger typed option bundles, which increases the risk of inconsistent combinations in derived implementations.

## Test/Build Signals
Header build risk is moderate because it defines the common inheritance and friend relationships in the find subsystem. Tests should treat the path-label ordering and debug-state hooks as contract-level behavior.
