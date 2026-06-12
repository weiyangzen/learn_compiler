# Research: sources/cmake/Tests/RunCMake/MacOSVersions/MacOSVersions.cmake

## Purpose
This CMake script encodes a focused `MacOSVersions` test case. It uses commands such as `enable_language, add_library, set_target_properties` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, add_library, set_target_properties`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `add_library, set_target_properties` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MacOSVersions` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, add_library, set_target_properties`. Companion artifacts mentioned in-file: `foo.c`. File snapshot: enable_language(C) add_library(foo SHARED foo.c) set_target_properties(foo PROPERTIES
