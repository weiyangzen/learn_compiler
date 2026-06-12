# Research: sources/cmake/Tests/RunCMake/MSVCDebugInformationFormat/CMP0141-OLD.cmake

## Purpose
This CMake script encodes a focused `MSVCDebugInformationFormat` test case. It uses commands such as `cmake_policy, include` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, include`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `CMP0141-common.cmake`. Referenced companion files: `CMP0141-common.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MSVCDebugInformationFormat` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, include`. Companion artifacts mentioned in-file: `CMP0141-common.cmake`. File snapshot: cmake_policy(SET CMP0141 OLD) include(CMP0141-common.cmake)
