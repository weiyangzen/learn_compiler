# Research: sources/cmake/Tests/RunCMake/LinkLibrariesStrategy/Duplicate-REORDER_MINIMALLY.cmake

## Purpose
This CMake script encodes a focused `LinkLibrariesStrategy` test case. It uses commands such as `set, include` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, include`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `Duplicate-common.cmake`. Referenced companion files: `Duplicate-common.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkLibrariesStrategy` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, include`. Companion artifacts mentioned in-file: `Duplicate-common.cmake`. File snapshot: set(CMAKE_LINK_LIBRARIES_STRATEGY REORDER_MINIMALLY) include(Duplicate-common.cmake)
