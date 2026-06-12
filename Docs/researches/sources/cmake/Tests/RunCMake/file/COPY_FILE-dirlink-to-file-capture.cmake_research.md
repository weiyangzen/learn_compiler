# Research: sources/cmake/Tests/RunCMake/file/COPY_FILE-dirlink-to-file-capture.cmake

## Purpose
This CMake script defines or exercises the `COPY_FILE-dirlink-to-file-capture` scenario in the `file` test area. It uses commands such as `set, file, message, if, endif` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file, message, if, endif`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, oldname, newname, result`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, message, if, endif` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `set, file, message, if, endif`. File snapshot: set(oldname "${CMAKE_CURRENT_BINARY_DIR}/input") set(newname "${CMAKE_CURRENT_BINARY_DIR}/output") file(MAKE_DIRECTORY "${oldname}") file(COPY_FILE "${oldname}" "${newname}" RESULT result)
