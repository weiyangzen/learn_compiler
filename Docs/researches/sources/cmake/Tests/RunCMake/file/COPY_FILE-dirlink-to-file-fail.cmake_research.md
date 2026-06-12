# Research: sources/cmake/Tests/RunCMake/file/COPY_FILE-dirlink-to-file-fail.cmake

## Purpose
This CMake script defines or exercises the `COPY_FILE-dirlink-to-file-fail` scenario in the `file` test area. It uses commands such as `set, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, oldname, newname`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, file`. File snapshot: set(oldname "${CMAKE_CURRENT_BINARY_DIR}/input") set(newname "${CMAKE_CURRENT_BINARY_DIR}/output") file(MAKE_DIRECTORY "${oldname}") file(COPY_FILE "${oldname}" "${newname}")
