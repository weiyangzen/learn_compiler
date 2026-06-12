# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/macro.cmake

## Purpose
This CMake script defines reusable test logic around `recursive` and drives a targeted `MaxRecursionDepth` scenario through CMake commands such as `macro, message, math, recursive`.

## Important APIs/Data Structures
Defined macros/functions: `recursive`. Primary CMake commands: `macro, message, math, recursive, endmacro`. Key variables referenced: `x, y`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `macro` and continues through `message, math, recursive, endmacro` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `macro, message, math, recursive, endmacro`. File snapshot: macro(recursive x) message("${x}") math(EXPR y "${x} + 1")
