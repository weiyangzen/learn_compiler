# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/variable_watch.cmake

## Purpose
This CMake script defines reusable test logic around `update_x` and drives a targeted `MaxRecursionDepth` scenario through CMake commands such as `function, message, math, variable_watch`.

## Important APIs/Data Structures
Defined macros/functions: `update_x`. Primary CMake commands: `function, message, math, variable_watch, set, endfunction`. Key variables referenced: `x, y`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `function` and continues through `message, math, variable_watch, set, endfunction` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MaxRecursionDepth` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `function, message, math, variable_watch, set, endfunction`. File snapshot: function(update_x) message("${x}") math(EXPR y "${x} + 2")
