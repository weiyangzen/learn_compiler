# Research: sources/cmake/Tests/RunCMake/LinkItemValidation/CMP0028-NEW-iface.cmake

## Purpose
This CMake script encodes a focused `LinkItemValidation` test case. It uses commands such as `cmake_policy, add_library, target_link_libraries` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, add_library, target_link_libraries`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `add_library, target_link_libraries` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `empty.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkItemValidation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, add_library, target_link_libraries`. Companion artifacts mentioned in-file: `empty.c`. File snapshot: cmake_policy(SET CMP0028 NEW) add_library(iface INTERFACE) target_link_libraries(iface INTERFACE External::Library)
