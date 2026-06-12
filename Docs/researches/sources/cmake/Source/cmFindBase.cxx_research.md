# Research: sources/cmake/Source/cmFindBase.cxx

## Purpose
This file implements the shared argument parsing, search-path population, cache/variable normalization, validator execution, and debug/configure-log reporting used by most `find_*` commands in CMake.

## Important APIs/Data Structures
- `ParseArguments` is the main front end. It strips `DOC`, `NO_CACHE`, and `ENV`, parses names/paths/hints/path suffixes, handles `REQUIRED`/`OPTIONAL`, registry view selection, and `VALIDATOR`.
- `ExpandPaths` and the `Fill*Path` helpers populate labeled search-path buckets: package roots, CMake variables, CMake environment, user hints, system environment, CMake system paths, and user guesses.
- `GetInitialState`, `NormalizeFindResult`, and `StoreFindResult` manage cache interaction, `NOTFOUND` handling, and policies `CMP0125`/`CMP0126`.
- `Validate` runs a user-specified function in an isolated variable/policy scope and expects it to modify a generated validator-status variable.
- `cmFindBaseDebugState` collects failed/found search locations and writes both debug output and configure-log events.

## Control Flow
`ParseArguments` first canonicalizes the raw argument list, then short-circuits if the variable is already found in the current or cache state. Otherwise it selects default search/root/mac modes, parses command-specific options, synthesizes default documentation, converts old-style shorthand into modern form when needed, expands path sources, and computes final search paths with ignore filtering. After a subclass performs the actual filesystem search, `NormalizeFindResult` or `StoreFindResult` updates normal variables and/or cache entries according to policy and `NO_CACHE`. If `REQUIRED` search fails, the file emits a fatal error and marks the global fatal-error state.

## Dependencies
The implementation depends heavily on `cmMakefile`, `cmExecutionStatus`, `cmState`, `cmCMakePath`, `cmSearchPath`, `cmSystemTools`, `cmWindowsRegistry`, and several policy/configure-log helpers. It also uses `cmListFileFunction` to invoke validator functions indirectly.

## Integration Points
This is the core shared layer beneath `cmFindLibraryCommand` and, through other base classes, `cmFindFileCommand`. It also integrates with the surrounding configure infrastructure through the cache, `cmake` instance working directory, configure log, and `FindPackageRootPathStack`.

## Risks
The behavior surface is broad and policy-driven. `CMP0125` changes path normalization semantics for already-found variables, `CMP0126` changes normal-variable updates after cache writes, and validators execute user code during search. Search-path content depends on environment variables, CMake variables, system prefixes, staging/install-prefix bookkeeping, and root-path mode, so regression risk is high whenever one branch changes.

## Test/Build Signals
This file demands broad integration testing: old-style versus new-style syntax, `NO_CACHE`, `DOC`, `ENV`, validator acceptance/rejection, `REQUIRED` failure, root-path handling, install-prefix removal/addition, policy-dependent normalization, and emitted debug/configure-log content. Build sensitivity includes Windows-registry support and non-bootstrap configure-log branches.
