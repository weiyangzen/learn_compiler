# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/ConfigSources.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `add_library` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_library`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/iface.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library`. Companion artifacts mentioned in-file: `/iface.c`. File snapshot: # Test an interface library added to the build system by a per-config source. add_library(iface INTERFACE $<$<CONFIG:NotAConfig>:${CMAKE_CURRENT_SOURCE_DIR}/iface.c>)
