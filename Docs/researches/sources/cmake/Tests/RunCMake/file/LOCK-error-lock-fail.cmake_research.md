# Research: sources/cmake/Tests/RunCMake/file/LOCK-error-lock-fail.cmake

## Purpose
This CMake script defines or exercises the `LOCK-error-lock-fail` scenario in the `file` test area. It uses commands such as `set, FILE, file` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, FILE, file`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, lfile`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `FILE, file` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, FILE, file`. File snapshot: set(lfile "${CMAKE_CURRENT_BINARY_DIR}/file-to-lock") FILE(WRITE "${lfile}" "") # Try to lock file '${lfile}/cmake.lock'. Since `lfile` is not a directory # expected that operation will fail.
