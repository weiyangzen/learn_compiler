# Research: sources/cmake/Tests/CMakeLib/PseudoMemcheck/NoLog/CMakeLists.txt

## Purpose
Builds dummy memcheck binaries that succeed but intentionally do not emit the expected log file, enabling negative-path memcheck error handling tests.

## Important APIs/Data Structures
- Generates `ret0.c` from a literal source template written with `file(WRITE)`.
- Loops through pseudo tool names `valgrind`, `purify`, and `BC`.
- Uses `set_target_properties(... OUTPUT_NAME ...)` to impersonate those tools.

## Control Flow
- Writes a one-line C source returning success.
- Configures the source into the binary tree.
- Builds three executables whose only purpose is to omit the logging side effect expected by higher-level memcheck logic.

## Dependencies
- Pure CMake and C compiler support; no explicit library linkage is needed.

## Integration Points
- Included from the parent `PseudoMemcheck` directory to support error-case tests around missing memcheck output artifacts.

## Risks
- The behavior is intentionally incomplete; using these binaries outside the targeted negative tests would give misleading results.
- Output-name spoofing means test environment isolation matters.

## Test/Build Signals
- Fixture-only subdirectory that produces helper executables rather than standalone tests.
