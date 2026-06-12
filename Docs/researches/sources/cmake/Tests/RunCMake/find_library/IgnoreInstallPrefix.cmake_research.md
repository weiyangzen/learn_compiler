# Research: sources/cmake/Tests/RunCMake/find_library/IgnoreInstallPrefix.cmake

## Purpose
This CMake script defines or exercises the `IgnoreInstallPrefix` scenario in the `find_library` test area. It uses commands such as `set, list, file, find_library, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, list, file, find_library, message, unset`. Key variables referenced: `CMAKE_CURRENT_BINARY_DIR, CREATED_LIBRARY, ENV_PATH, ENV_CMAKE_PREFIX_PATH`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `list, file, find_library, message, unset` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, list, file, find_library, message, unset`. File snapshot: set(ENV_PATH "$ENV{PATH}") set(ENV_CMAKE_PREFIX_PATH "$ENV{CMAKE_PREFIX_PATH}") set(ENV{PATH} "") set(ENV{CMAKE_PREFIX_PATH} "")
