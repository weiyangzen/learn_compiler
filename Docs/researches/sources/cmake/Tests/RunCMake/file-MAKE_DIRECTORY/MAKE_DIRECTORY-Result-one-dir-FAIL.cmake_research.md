# Research: sources/cmake/Tests/RunCMake/file-MAKE_DIRECTORY/MAKE_DIRECTORY-Result-one-dir-FAIL.cmake

## Purpose
This CMake script defines or exercises the `MAKE_DIRECTORY-Result-one-dir-FAIL` scenario in the `file-MAKE_DIRECTORY` test area. It uses commands such as `file, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `file, message`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, resultVal`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-MAKE_DIRECTORY`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `file, message`. File snapshot: file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/file" "") file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/file/directory" RESULT resultVal) message(STATUS "Result=${resultVal}")
