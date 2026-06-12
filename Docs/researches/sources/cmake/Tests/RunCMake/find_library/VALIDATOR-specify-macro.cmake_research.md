# Research: sources/cmake/Tests/RunCMake/find_library/VALIDATOR-specify-macro.cmake

## Purpose
This CMake script defines or exercises the `VALIDATOR-specify-macro` scenario in the `find_library` test area. It uses commands such as `macro, endmacro, find_library, add_subdirectory` to probe one narrow behavior contract.

## Important APIs/Data Structures
Defined macros/functions: `CHECK`. Primary CMake commands: `macro, endmacro, find_library, add_subdirectory`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `macro` and continues through `endmacro, find_library, add_subdirectory` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `input.txt`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `macro, endmacro, find_library, add_subdirectory`. File snapshot: macro(CHECK result path) endmacro() find_library(result NAMES input.txt VALIDATOR check) add_subdirectory(subdir)
