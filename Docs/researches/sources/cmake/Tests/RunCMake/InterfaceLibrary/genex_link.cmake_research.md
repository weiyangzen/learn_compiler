# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/genex_link.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `enable_language, set, file, add_library, set_target_properties` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, file, add_library, set_target_properties, add_executable, target_include_directories, target_link_libraries`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, _main_cpp, CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, file, add_library, set_target_properties, add_executable` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/main.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, file, add_library, set_target_properties, add_executable`. Companion artifacts mentioned in-file: `/main.c`. File snapshot: enable_language(CXX) set(_main_cpp ${CMAKE_CURRENT_BINARY_DIR}/main.cpp) file(WRITE ${_main_cpp}
