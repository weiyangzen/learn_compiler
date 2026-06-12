# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/unique_dependencies.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `add_library, add_custom_target, add_dependencies, set_property` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_library, add_custom_target, add_dependencies, set_property`. Key variables referenced: `CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `add_custom_target, add_dependencies, set_property` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library, add_custom_target, add_dependencies, set_property`. File snapshot: # Make two interface libraries. add_library(lib1 INTERFACE) add_library(lib2 INTERFACE)
