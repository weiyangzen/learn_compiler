# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/ShortObjectDoesntChangeInstall.cmake

## Purpose
This CMake script encodes a focused `IntermediateDirStrategy` test case. It uses commands such as `set, enable_language, add_library, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, enable_language, add_library, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `enable_language, add_library, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `subdir/obj.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `IntermediateDirStrategy` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, enable_language, add_library, install`. Companion artifacts mentioned in-file: `subdir/obj.c`. File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY SHORT CACHE STRING "" FORCE) enable_language(C) add_library(objlib OBJECT subdir/obj.c)
