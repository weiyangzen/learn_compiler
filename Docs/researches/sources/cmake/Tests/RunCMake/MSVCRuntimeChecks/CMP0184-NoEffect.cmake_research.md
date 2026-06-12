# Research: sources/cmake/Tests/RunCMake/MSVCRuntimeChecks/CMP0184-NoEffect.cmake

## Purpose
This CMake script encodes a focused `MSVCRuntimeChecks` test case. It uses commands such as `include, cmake_policy` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, cmake_policy`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `cmake_policy` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `CMP0184-common.cmake`. Referenced companion files: `CMP0184-common.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MSVCRuntimeChecks` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include, cmake_policy`. Companion artifacts mentioned in-file: `CMP0184-common.cmake`. File snapshot: include(CMP0184-common.cmake) # Setting this policy after enable_language command has no effect. cmake_policy(SET CMP0184 NEW)
