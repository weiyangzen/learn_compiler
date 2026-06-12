# Research: sources/cmake/Tests/Visibility/verify.cmake

## Purpose
- This CMake script performs a focused verification or helper role for the test scenario around `sources/cmake/Tests/Visibility/verify.cmake`.

## Important APIs/Data Structures
- Key CMake commands used here include: `execute_process()`, `if()`, `message()`, `endif()`.
- Important variables referenced in the script include: `CMAKE_NM`, `TEST_LIBRARY_PATH`, `RESULT`, `RESULT`, `OUTPUT`, `ERROR`, `OUTPUT`, `CMAKE_MATCH_1`, `OUTPUT`.

## Control Flow
- The script reads or inspects generated artifacts, derives intermediate lists, and fails fast with `message(FATAL_ERROR ...)` when expectations are not met.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `CMakeLists.txt`, `bar.c`, `foo.cpp`, `hidden.c`, `shared.c`, `shared.cpp`.

## Integration Points
- The script integrates into the test harness by turning missing files, property mismatches, or package-content regressions into configure/test failures.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.

## Test/Build Signals
- Negative test signaling is explicit: expectation failures terminate CMake with `FATAL_ERROR`.
