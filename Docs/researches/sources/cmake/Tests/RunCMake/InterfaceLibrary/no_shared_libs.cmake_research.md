# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/no_shared_libs.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `set_property, add_library, target_compile_definitions` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set_property, add_library, target_compile_definitions`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set_property` and continues through `add_library, target_compile_definitions` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set_property, add_library, target_compile_definitions`. File snapshot: set_property(GLOBAL PROPERTY TARGET_SUPPORTS_SHARED_LIBS FALSE) add_library(foo INTERFACE) target_compile_definitions(foo INTERFACE FOO_DEFINE)
