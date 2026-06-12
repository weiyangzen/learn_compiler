# Research: sources/ccache/cmake/StandardWarnings.cmake

## Purpose
This module defines the `standard_warnings` interface target, providing the project-wide warning policy used by first-party product and test code.

## Important APIs/Data Structures
- Interface target: `standard_warnings`.
- Option: `WARNINGS_AS_ERRORS`, defaulting to true in developer mode and false otherwise.
- Compiler warning list variable: `CCACHE_COMPILER_WARNINGS`.

## Control Flow
It creates the interface target, chooses the default warnings-as-errors behavior based on `CCACHE_DEV_MODE`, seeds `-Wall` for non-MSVC builds, conditionally includes `DevModeWarnings.cmake`, and then attaches the final warning list to the interface target.

## Dependencies
It depends on `CCACHE_DEV_MODE` and, in developer builds, on `DevModeWarnings.cmake` to extend the warning set.

## Integration Points
- `src/ccache/CMakeLists.txt` links `standard_warnings` into `ccache_framework` and `test-lockfile`.
- Keeps third-party code insulated because the module comment explicitly excludes that use case.

## Risks
Because warning severity changes between developer and user builds, a clean release build does not guarantee a clean dev build. That tradeoff is deliberate but worth remembering.

## Test/Build Signals
Successful compilation under the configured warning policy is the direct signal. Developer builds should surface warnings earlier because of this module.
