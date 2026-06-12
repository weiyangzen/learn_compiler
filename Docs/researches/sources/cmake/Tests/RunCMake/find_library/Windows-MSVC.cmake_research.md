# Research: sources/cmake/Tests/RunCMake/find_library/Windows-MSVC.cmake

## Purpose
This CMake script defines or exercises the `Windows-MSVC` scenario in the `find_library` test area. It uses commands such as `enable_language, find_library, message` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, find_library, message`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR, STATIC_LIBRARY, MESON_STATIC_LIBRARY, RUSTC_IMPORT_LIBRARY`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `find_library, message` as conditions, loops, and helpers permit.

## Dependencies
It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `find_library`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, find_library, message`. File snapshot: enable_language(C) find_library(STATIC_LIBRARY NAMES static NO_DEFAULT_PATH PATHS ${CMAKE_CURRENT_SOURCE_DIR}/Windows-MSVC) message(STATUS "STATIC_LIBRARY='${STATIC_LIBRARY}'") find_library(MESON_STATIC_LIBRARY NAMES meson_static NO_DEFAULT_PATH PATHS ${CMAKE_CURRENT_SOURCE_DIR}/Windows-MSVC)
