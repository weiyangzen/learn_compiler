# Research: sources/cmake/Tests/RunCMake/find_library/FromScriptMode.cmake

## Purpose
This CMake script defines or exercises the `FromScriptMode` scenario in the `find_library` test area. It uses commands such as `if, file, endif, set, find_library` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `if, file, endif, set, find_library, message`. Key variables referenced: `TEMP_DIR, CREATED_LIBRARY`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `file, endif, set, find_library, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `if, file, endif, set, find_library, message`. File snapshot: if(TEMP_DIR) file(REMOVE_RECURSE "${TEMP_DIR}") file(MAKE_DIRECTORY "${TEMP_DIR}") file(MAKE_DIRECTORY "${TEMP_DIR}/lib")
