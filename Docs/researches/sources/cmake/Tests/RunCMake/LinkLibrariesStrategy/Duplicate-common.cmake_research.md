# Research: sources/cmake/Tests/RunCMake/LinkLibrariesStrategy/Duplicate-common.cmake

## Purpose
This CMake script encodes a focused `LinkLibrariesStrategy` test case. It uses commands such as `enable_language, add_library, set_property, add_executable, target_link_libraries` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, add_library, set_property, add_executable, target_link_libraries`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `add_library, set_property, add_executable, target_link_libraries` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `Duplicate.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkLibrariesStrategy` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, add_library, set_property, add_executable, target_link_libraries`. Companion artifacts mentioned in-file: `Duplicate.c`. File snapshot: enable_language(C) add_library(A INTERFACE IMPORTED) add_library(B INTERFACE IMPORTED)
