# Research: sources/cmake/Tests/CustomTransitiveProperties/check.cmake

## Purpose
This helper CMake script belongs to the custom-transitive-properties fixture that inspects transitive custom properties and link interface expansion and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `set` command.
- Leans on the `include` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> include` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Includes helper script or module `${CMAKE_CURRENT_LIST_DIR}/check-common.cmake`.
- References sibling file `check-common.cmake`.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `check-args.c`, `check-common.cmake`, `main.c`, `main10.c`, `main20.c`.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
