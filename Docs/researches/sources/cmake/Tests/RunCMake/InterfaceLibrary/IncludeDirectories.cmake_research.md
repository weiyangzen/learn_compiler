# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/IncludeDirectories.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `cmake_policy, include_directories, add_library, target_sources, set_property` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, include_directories, add_library, target_sources, set_property`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `include_directories, add_library, target_sources, set_property` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `iface.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, include_directories, add_library, target_sources, set_property`. Companion artifacts mentioned in-file: `iface.c`. File snapshot: cmake_policy(SET CMP0076 NEW) include_directories(Inc1 Inc2) add_library(iface INTERFACE)
