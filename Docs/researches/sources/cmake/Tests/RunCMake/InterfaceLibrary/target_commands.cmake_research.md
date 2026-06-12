# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/target_commands.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `add_library, target_link_libraries, target_include_directories, target_compile_definitions` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_library, target_link_libraries, target_include_directories, target_compile_definitions`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `target_link_libraries, target_include_directories, target_compile_definitions` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library, target_link_libraries, target_include_directories, target_compile_definitions`. File snapshot: add_library(iface INTERFACE) target_link_libraries(iface PRIVATE foo) target_link_libraries(iface PUBLIC foo)
