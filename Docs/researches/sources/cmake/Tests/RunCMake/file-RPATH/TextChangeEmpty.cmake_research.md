# Research: sources/cmake/Tests/RunCMake/file-RPATH/TextChangeEmpty.cmake

## Purpose
This CMake script defines or exercises the `TextChangeEmpty` scenario in the `file-RPATH` test area. It uses commands such as `set, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, f`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/not_a_binary.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-RPATH`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, file`. File snapshot: set(f "${CMAKE_CURRENT_BINARY_DIR}/not_a_binary.txt") file(WRITE "${f}" "Not a binary.\n") file(RPATH_CHANGE FILE "${f}" OLD_RPATH "/old/rpath" NEW_RPATH "")
