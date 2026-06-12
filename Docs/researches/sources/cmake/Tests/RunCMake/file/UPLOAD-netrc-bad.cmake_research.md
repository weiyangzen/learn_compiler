# Research: sources/cmake/Tests/RunCMake/file/UPLOAD-netrc-bad.cmake

## Purpose
This CMake script defines or exercises the `UPLOAD-netrc-bad` scenario in the `file` test area. It uses commands such as `if, set, endif, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `if, set, endif, file`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, slash, CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `set, endif, file` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/UPLOAD-netrc-bad.txt, /netrc-bad.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `if, set, endif, file`. File snapshot: if(NOT "${CMAKE_CURRENT_SOURCE_DIR}" MATCHES "^/") set(slash /) endif() file(UPLOAD "" "" NETRC)
