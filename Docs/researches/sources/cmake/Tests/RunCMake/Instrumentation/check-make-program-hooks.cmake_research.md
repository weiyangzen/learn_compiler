# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-make-program-hooks.cmake

## Purpose
This CMake script defines reusable test logic around `hasPostBuildArtifacts` and drives a targeted `Instrumentation` scenario through CMake commands such as `set, if, else, file`.

## Important APIs/Data Structures
Defined macros/functions: `hasPostBuildArtifacts`. Primary CMake commands: `set, if, else, file, string, endif, macro, endmacro`. Key variables referenced: `v1, preBuildErrors, data, NUM_TRIES, CMAKE_COMMAND, DELAY, postBuildErrors`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, else, file, string, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/preBuild.h, /postBuild.h`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `set, if, else, file, string, endif`. Companion artifacts mentioned in-file: `/preBuild.h, /postBuild.h`. File snapshot: set(NUM_TRIES 30) set(DELAY 1) if (NOT EXISTS ${v1}/preBuild.hook)
