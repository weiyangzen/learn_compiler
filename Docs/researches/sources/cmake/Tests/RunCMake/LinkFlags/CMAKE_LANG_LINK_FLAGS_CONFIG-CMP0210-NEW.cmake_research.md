# Research: sources/cmake/Tests/RunCMake/LinkFlags/CMAKE_LANG_LINK_FLAGS_CONFIG-CMP0210-NEW.cmake

## Purpose
This CMake script encodes a focused `LinkFlags` test case. It uses commands such as `cmake_policy, set, if, string, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, set, if, string, endif, add_library, add_executable`. Key variables referenced: `CMAKE_START_TEMP_FILE, CMAKE_C_LINK_EXECUTABLE, CMAKE_END_TEMP_FILE, CMAKE_C_CREATE_SHARED_LIBRARY, CMAKE_C_CREATE_SHARED_MODULE, pre, obj`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `set, if, string, endif, add_library` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `LinkFlagsLib.c, LinkFlagsExe.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkFlags` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, set, if, string, endif, add_library`. Companion artifacts mentioned in-file: `LinkFlagsLib.c, LinkFlagsExe.c`. File snapshot: cmake_policy(SET CMP0210 NEW) set(CMAKE_VERBOSE_MAKEFILE TRUE) if (CMAKE_GENERATOR MATCHES "Borland|NMake")
