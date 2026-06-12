# Research: sources/cmake/Source/cmUnsetCommand.cxx

## Purpose
Implements the CMake-language `unset()` command for normal variables, cache entries, parent-scope forwarding, and environment variables.

## Important APIs/Data Structures
Exports `cmUnsetCommand(...)`. It uses `cmExecutionStatus` for error reporting and scope mutation, `cmMakefile` for normal/cache variable removal, and string helpers like `cmHasLiteralPrefix` and `cmHasSuffix` to parse `ENV{}` and `CACHE{}` forms.

## Control Flow
The function first validates arity, then dispatches by argument shape. `ENV{VAR}` unsets an environment variable, `CACHE{VAR}` removes a cache definition, one bare argument removes a normal definition, `VAR CACHE` removes a cache entry, and `VAR PARENT_SCOPE` raises a null value into the parent scope. Any other second argument is rejected as invalid.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmStringAlgorithms`, and `cmSystemTools`. The environment-variable branch is excluded under `CMAKE_BOOTSTRAP`.

## Integration Points
This command participates in normal CMake variable semantics and interacts directly with makefile scope handling and the cache store.

## Risks
The `ENV{}` parsing only checks for a minimum length and prefix, not an explicit trailing `}` in the same way as the `CACHE{}` branch, so malformed inputs rely on string slicing conventions. Behavior also differs materially between normal variables, cache entries, and parent scope, so documentation and tests need to match command syntax precisely.

## Test/Build Signals
The implementation is small and branch-oriented, which makes it a good candidate for command-level tests. Build signals include the bootstrap guard around `UnsetEnv` and the absence of platform-specific code beyond environment mutation.
