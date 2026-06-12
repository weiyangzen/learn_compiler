# Research: sources/cmake/Tests/RunCMake/MSVCRuntimeTypeInfo/CMP0117-common.cmake

## Purpose
This CMake script encodes a focused `MSVCRuntimeTypeInfo` test case. It uses commands such as `enable_language, cmake_policy, if, message, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, cmake_policy, if, message, endif, else`. Key variables referenced: `CMAKE_CXX_FLAGS, CMAKE_MATCH_1`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `cmake_policy, if, message, endif, else` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MSVCRuntimeTypeInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, cmake_policy, if, message, endif, else`. File snapshot: enable_language(CXX) cmake_policy(GET CMP0117 cmp0117) if(cmp0117 STREQUAL "NEW")
