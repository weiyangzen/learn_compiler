# Research: sources/cmake/Tests/RunCMake/InstallParallel/install.cmake

## Purpose
This CMake script encodes a focused `InstallParallel` test case. It uses commands such as `install, if, set_property, endif, add_subdirectory` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `install, if, set_property, endif, add_subdirectory`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `install` and continues through `if, set_property, endif, add_subdirectory` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/CMakeLists.txt, root.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallParallel` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `install, if, set_property, endif, add_subdirectory`. Companion artifacts mentioned in-file: `/CMakeLists.txt, root.txt`. File snapshot: install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt TYPE DATA RENAME root.txt) if (INSTALL_PARALLEL) set_property(GLOBAL PROPERTY INSTALL_PARALLEL ON)
