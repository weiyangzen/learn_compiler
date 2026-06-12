# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/CMakeLists.txt

## Purpose
This top-level test list configures the `InstallExportsAsPackageInfo` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `cmake_minimum_required, project, include`. Key variables referenced: `RunCMake_TEST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `project, include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${RunCMake_TEST}.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallExportsAsPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, project, include`. File snapshot: cmake_minimum_required(VERSION 4.2) project(${RunCMake_TEST} NONE) include(${RunCMake_TEST}.cmake)
