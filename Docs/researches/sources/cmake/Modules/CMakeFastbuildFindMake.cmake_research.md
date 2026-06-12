# Research: sources/cmake/Modules/CMakeFastbuildFindMake.cmake

## Purpose
This tiny helper selects FASTBuild's `fbuild` executable as the build program for generators that emit FASTBuild `.bff` files. It exists to populate `CMAKE_MAKE_PROGRAM` with the correct driver.

## Important APIs/data structures
The only meaningful variable is `CMAKE_MAKE_PROGRAM`, which is set via `find_program` and then marked advanced in the cache. The documentation string identifies it as the program used to build from FASTBuild files.

## Control flow
The module runs a single `find_program` lookup for `fbuild` and stores the result in `CMAKE_MAKE_PROGRAM`. It then hides that cache entry from normal views with `mark_as_advanced`.

## Dependencies
It depends only on the external `fbuild` executable being reachable through PATH or standard search locations. No other module-local helpers or templates are involved.

## Integration points
Generators or platform setup code that select FASTBuild include this file to teach the rest of CMake which executable to invoke for build steps. Once set, `CMAKE_MAKE_PROGRAM` is consumed by generator-driven build and IDE open-project commands.

## Risks
Because it does no validation beyond existence, any incompatible `fbuild` executable on PATH will still be accepted. The file also assumes FASTBuild support is entirely captured by selecting the build driver, leaving all deeper compatibility concerns to the generator implementation.

## Test/build signals
Success is simply a non-empty `CMAKE_MAKE_PROGRAM` cache entry pointing at `fbuild`. Failure is usually deferred: if `find_program` cannot locate the tool, later build invocation steps will complain about a missing make program.
