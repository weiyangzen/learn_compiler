# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/IMPORTED_LIBNAME-non-iface.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `add_custom_target, set_property, add_library, add_executable` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_target, set_property, add_library, add_executable`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_target` and continues through `set_property, add_library, add_executable` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_target, set_property, add_library, add_executable`. File snapshot: add_custom_target(MyCustom) set_property(TARGET MyCustom PROPERTY IMPORTED_LIBNAME item1) set_property(TARGET MyCustom APPEND PROPERTY IMPORTED_LIBNAME item2)
