# Research: sources/cmake/Tests/RunCMake/file-RPATH/TextCheckEmpty.cmake

## Purpose
This CMake script defines or exercises the `TextCheckEmpty` scenario in the `file-RPATH` test area. It uses commands such as `set, file, if, message, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file, if, message, endif`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, f`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, if, message, endif` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/not_a_binary.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-RPATH`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `set, file, if, message, endif`. File snapshot: set(f "${CMAKE_CURRENT_BINARY_DIR}/not_a_binary.txt") file(WRITE "${f}" "Not a binary.\n") file(RPATH_CHECK FILE "${f}" RPATH "") if(NOT EXISTS "${f}")
