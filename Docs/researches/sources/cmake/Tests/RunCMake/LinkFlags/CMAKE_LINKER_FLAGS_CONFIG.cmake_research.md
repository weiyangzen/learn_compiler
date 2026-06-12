# Research: sources/cmake/Tests/RunCMake/LinkFlags/CMAKE_LINKER_FLAGS_CONFIG.cmake

## Purpose
This CMake script encodes a focused `LinkFlags` test case. It uses commands such as `set, add_library, add_executable` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, add_library, add_executable`. Key variables referenced: `pre, obj`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `add_library, add_executable` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `LinkFlagsLib.c, LinkFlagsExe.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkFlags` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, add_library, add_executable`. Companion artifacts mentioned in-file: `LinkFlagsLib.c, LinkFlagsExe.c`. File snapshot: set(CMAKE_SHARED_LINKER_FLAGS_RELEASE ${pre}BADFLAG_SHARED_RELEASE${obj}) add_library(LinkFlags_shared SHARED LinkFlagsLib.c) set(CMAKE_MODULE_LINKER_FLAGS_RELEASE ${pre}BADFLAG_MODULE_RELEASE${obj})
