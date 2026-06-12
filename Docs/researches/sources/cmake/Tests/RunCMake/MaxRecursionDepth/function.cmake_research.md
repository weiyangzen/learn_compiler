# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/function.cmake

## Purpose
This CMake script defines reusable test logic around `recursive` and drives a targeted `MaxRecursionDepth` scenario through CMake commands such as `function, message, math, recursive`.

## Important APIs/Data Structures
Defined macros/functions: `recursive`. Primary CMake commands: `function, message, math, recursive, endfunction`. Key variables referenced: `x, y`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `message, math, recursive, endfunction` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `function, message, math, recursive, endfunction`. File snapshot: function(recursive x) message("${x}") math(EXPR y "${x} + 1")
