# Research: sources/cmake/Tests/RunCMake/MSVCRuntimeChecks/CMP0184-common.cmake

## Purpose
This CMake script encodes a focused `MSVCRuntimeChecks` test case. It uses commands such as `enable_language, cmake_policy, if, message, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, cmake_policy, if, message, endif, else, set, add_library`. Key variables referenced: `CMAKE_C_FLAGS_DEBUG`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `cmake_policy, if, message, endif, else` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `empty.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MSVCRuntimeChecks` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, cmake_policy, if, message, endif, else`. Companion artifacts mentioned in-file: `empty.c`. File snapshot: enable_language(C) cmake_policy(GET CMP0184 cmp0184) if(cmp0184 STREQUAL "NEW")
