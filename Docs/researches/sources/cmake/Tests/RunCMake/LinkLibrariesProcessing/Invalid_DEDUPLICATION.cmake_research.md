# Research: sources/cmake/Tests/RunCMake/LinkLibrariesProcessing/Invalid_DEDUPLICATION.cmake

## Purpose
This CMake script encodes a focused `LinkLibrariesProcessing` test case. It uses commands such as `enable_language, set, add_library, add_executable, target_link_libraries` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, add_library, add_executable, target_link_libraries`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, add_library, add_executable, target_link_libraries` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `lib.c, main.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkLibrariesProcessing` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, add_library, add_executable, target_link_libraries`. Companion artifacts mentioned in-file: `lib.c, main.c`. File snapshot: enable_language(C) set(CMAKE_C_LINK_LIBRARIES_PROCESSING ORDER=REVERSE DEDUPLICATION=WRONG) add_library(lib STATIC lib.c)
