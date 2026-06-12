# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/ExcludeFromAll.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `add_custom_command, add_library` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_command, add_library`. Key variables referenced: `CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_command` and continues through `add_library` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `iface.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_command, add_library`. Companion artifacts mentioned in-file: `iface.txt`. File snapshot: # Test an interface library with a custom command, but excluded from all. add_custom_command(OUTPUT iface.txt COMMAND ${CMAKE_COMMAND} -E touch iface.txt) add_library(iface INTERFACE EXCLUDE_FROM_ALL iface.txt)
