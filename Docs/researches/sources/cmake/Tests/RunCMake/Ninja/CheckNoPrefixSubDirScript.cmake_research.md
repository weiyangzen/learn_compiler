# Research: sources/cmake/Tests/RunCMake/Ninja/CheckNoPrefixSubDirScript.cmake

## Purpose
This CMake script encodes a focused `Ninja` test case. It uses commands such as `if, message, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `if, message, endif`. Key variables referenced: `CUR_BIN_DIR, NINJA_OUTPUT_PATH_PREFIX`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `message, endif` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `if, message, endif`. File snapshot: # Check that the prefix sub-directory is not repeated. if(NINJA_OUTPUT_PATH_PREFIX AND EXISTS "${CUR_BIN_DIR}/${NINJA_OUTPUT_PATH_PREFIX}") message(FATAL_ERROR
