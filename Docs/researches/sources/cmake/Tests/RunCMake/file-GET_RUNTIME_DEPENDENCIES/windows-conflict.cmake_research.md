# Research: sources/cmake/Tests/RunCMake/file-GET_RUNTIME_DEPENDENCIES/windows-conflict.cmake

## Purpose
This CMake script defines or exercises the `windows-conflict` scenario in the `file-GET_RUNTIME_DEPENDENCIES` test area. It uses commands such as `enable_language, set, file, add_library, foreach` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, file, add_library, foreach, endforeach, target_link_libraries, install, message`. Key variables referenced: `CMAKE_BINARY_DIR, test1_names, name, test2_names, CMAKE_INSTALL_PREFIX`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, file, add_library, foreach, endforeach` as conditions, loops, and helpers permit.

## Dependencies
Referenced companion files: `/path.c, /test1.c, /test2.c`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-GET_RUNTIME_DEPENDENCIES`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts. Branching or helper reuse increases the chance of generator-specific edge cases being missed.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, file, add_library, foreach, endforeach`. File snapshot: enable_language(C) set(test1_names path) set(test2_names path) file(WRITE "${CMAKE_BINARY_DIR}/path.c" "__declspec(dllexport) void path(void) {}\n")
