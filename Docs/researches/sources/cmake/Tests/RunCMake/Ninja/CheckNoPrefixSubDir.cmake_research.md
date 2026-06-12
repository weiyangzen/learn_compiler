# Research: sources/cmake/Tests/RunCMake/Ninja/CheckNoPrefixSubDir.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `add_custom_target` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_custom_target`. Key variables referenced: `CMAKE_COMMAND, CMAKE_NINJA_OUTPUT_PATH_PREFIX, CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_custom_target` and continues through `` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/CheckNoPrefixSubDirScript.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_custom_target`. Companion artifacts mentioned in-file: `/CheckNoPrefixSubDirScript.cmake`. File snapshot: add_custom_target(check_no_prefix_sub_dir ALL COMMAND "${CMAKE_COMMAND}" "-DNINJA_OUTPUT_PATH_PREFIX=${CMAKE_NINJA_OUTPUT_PATH_PREFIX}"
