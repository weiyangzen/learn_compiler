# Research: sources/cmake/Tests/RunCMake/file/INSTALL-FILES_FROM_DIR.cmake

## Purpose
This CMake script defines or exercises the `INSTALL-FILES_FROM_DIR` scenario in the `file` test area. It uses commands such as `set, file, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file, message`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, CMAKE_CURRENT_BINARY_DIR, dst, src`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, message` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `a.txt, a/b.txt, a/b/c.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, file, message`. File snapshot: set(src ${CMAKE_CURRENT_SOURCE_DIR}/from) set(dst ${CMAKE_CURRENT_BINARY_DIR}/from) file(REMOVE RECURSE ${dst}) message(STATUS "Before Installing")
