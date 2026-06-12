# Research: sources/cmake/Tests/RunCMake/InstallParallel/subdir-1/CMakeLists.txt

## Purpose
This top-level test list configures the `subdir-1` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `install, add_subdirectory`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `install` and continues through `add_subdirectory` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `/CMakeLists.txt, 1.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `subdir-1` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `install, add_subdirectory`. Companion artifacts mentioned in-file: `/CMakeLists.txt, 1.txt`. File snapshot: install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt TYPE DATA RENAME 1.txt) add_subdirectory(subdir-3) add_subdirectory(subdir-4)
