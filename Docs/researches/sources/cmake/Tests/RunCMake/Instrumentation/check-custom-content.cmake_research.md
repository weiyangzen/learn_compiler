# Research: sources/cmake/Tests/RunCMake/Instrumentation/check-custom-content.cmake

## Purpose
This CMake script encodes a focused `Instrumentation` test case. It uses commands such as `include, if, add_error, endif, file` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, if, add_error, endif, file, list, set, foreach`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, v1, num, content_file, contents, custom, firstFile, targets, targetData, firstN`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `if, add_error, endif, file, list` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/json.cmake`. Referenced companion files: `/json.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Instrumentation` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, if, add_error, endif, file, list`. Companion artifacts mentioned in-file: `/json.cmake`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/json.cmake) if (NOT IS_DIRECTORY "${v1}/data/content") add_error("Custom content directory does not exist.")
