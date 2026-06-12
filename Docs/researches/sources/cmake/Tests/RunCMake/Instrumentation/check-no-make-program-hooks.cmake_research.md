# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-no-make-program-hooks.cmake

## Purpose
This CMake script encodes a focused `Instrumentation` test case. It uses commands such as `if, set, endif` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `if, set, endif`. Key variables referenced: `v1`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `set, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/preBuild.h, /postBuild.h, /postCMakeBuild.h`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `if, set, endif`. Companion artifacts mentioned in-file: `/preBuild.h, /postBuild.h, /postCMakeBuild.h`. File snapshot: if (EXISTS ${v1}/preBuild.hook OR EXISTS ${v1}/postBuild.hook) set(RunCMake_TEST_FAILED "Got unexpected preBuild/postBuild hooks.") endif()
