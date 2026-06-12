# Research: sources/cmake/Tests/RunCMake/Ninja/AssumedSources.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `cmake_policy, enable_language, set_source_files_properties, add_executable, add_custom_target` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, enable_language, set_source_files_properties, add_executable, add_custom_target, add_dependencies`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CMAKE_COMMAND, CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `enable_language, set_source_files_properties, add_executable, add_custom_target, add_dependencies` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/target.c, /target-no-depends.c, gen-target.c, /dep.c, gen-target-no-depends.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, enable_language, set_source_files_properties, add_executable, add_custom_target, add_dependencies`. Companion artifacts mentioned in-file: `/target.c, /target-no-depends.c, gen-target.c, /dep.c, gen-target-no-depends.c`. File snapshot: cmake_policy(SET CMP0118 NEW) enable_language(C) set_source_files_properties(
