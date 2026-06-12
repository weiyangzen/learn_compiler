# Research: sources/cmake/Tests/RunCMake/InstallParallel/check-num-installs.cmake

## Purpose
This CMake script encodes a focused `InstallParallel` test case. It uses commands such as `file, list, if, set, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `file, list, if, set, endif`. Key variables referenced: `RunCMake_TEST_BINARY_DIR, len, INSTALL_COUNT`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `file` and continues through `list, if, set, endif` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallParallel` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `file, list, if, set, endif`. File snapshot: file(STRINGS ${RunCMake_TEST_BINARY_DIR}/.ninja_log lines ENCODING UTF-8) list(FILTER lines INCLUDE REGEX ".*install.*util") list(LENGTH lines len)
