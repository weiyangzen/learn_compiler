# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/FindRecursivePackage.cmake

## Purpose
This CMake script encodes a focused `MaxRecursionDepth` test case. It uses commands such as `message, math, find_package` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `message, math, find_package`. Key variables referenced: `x`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `message` and continues through `math, find_package` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `message, math, find_package`. File snapshot: message("${x}") math(EXPR x "${x} + 1") find_package(RecursivePackage)
