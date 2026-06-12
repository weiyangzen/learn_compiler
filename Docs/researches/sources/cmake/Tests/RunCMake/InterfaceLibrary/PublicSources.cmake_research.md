# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/PublicSources.cmake

## Purpose
This CMake script encodes a focused `InterfaceLibrary` test case. It uses commands such as `cmake_policy, enable_language, add_library, target_sources, target_link_libraries` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_policy, enable_language, add_library, target_sources, target_link_libraries, add_executable`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_policy` and continues through `enable_language, add_library, target_sources, target_link_libraries, add_executable` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `iface.c, iface_broken.c, use_iface.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InterfaceLibrary` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_policy, enable_language, add_library, target_sources, target_link_libraries, add_executable`. Companion artifacts mentioned in-file: `iface.c, iface_broken.c, use_iface.c`. File snapshot: cmake_policy(SET CMP0076 NEW) enable_language(C) # Test that an interface library can have PUBLIC sources.
