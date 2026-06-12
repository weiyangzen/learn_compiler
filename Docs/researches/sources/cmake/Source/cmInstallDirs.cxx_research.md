# Research: sources/cmake/Source/cmInstallDirs.cxx

## Purpose
Provides default destination-directory helpers for install command code, following GNU-style install directory variables with fallback guesses.

## Important APIs/Data Structures
- Internal `GetDirectory` fetches a `CMAKE_INSTALL_*DIR` variable or returns a fallback.
- Namespace functions cover runtime, archive, library, include, sysconf, shared state, local state, run state, data root, data, info, locale, man, doc, and libexec directories.
- `GetDirectoryForType` maps install `TYPE` strings like `BIN`, `LIB`, or `DOC` to the corresponding helper.

## Control Flow
Each exported helper calls `GetDirectory` with a variable name and fallback string; some helpers compose on others, such as `GetRunStateDirectory` using local-state and `GetDataDirectory` using data-root. `GetDirectoryForType` is a linear string-dispatch function.

## Dependencies
Depends on `cmMakefile`, `cmValue`, and `cmStringAlgorithms`.

## Integration Points
Used heavily by `cmInstallCommand.cxx` to supply default destinations when install signatures specify `TYPE` or omit explicit `DESTINATION` fields.

## Risks
The mapping is intentionally policy-free and string-based, so new install types must be added manually in lockstep with parser support. Incorrect defaults affect generated install layouts globally.

## Test/Build Signals
Tests should cover overridden cache variables and default fallback behavior across all supported `TYPE` values. Build signal alone is weak because the functions are simple.
