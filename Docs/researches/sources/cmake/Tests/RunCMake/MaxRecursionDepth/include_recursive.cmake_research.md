# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/include_recursive.cmake

## Purpose
This CMake script encodes a focused `MaxRecursionDepth` test case. It uses commands such as `message, math, include` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `message, math, include`. Key variables referenced: `x, CMAKE_CURRENT_LIST_FILE`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `math, include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_FILE}`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `message, math, include`. File snapshot: message("${x}") math(EXPR x "${x} + 1") include("${CMAKE_CURRENT_LIST_FILE}")
