# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/SampleExport.cmake

## Purpose
This CMake script encodes a focused `InstallExportsAsPackageInfo` test case. It uses commands such as `cmake_minimum_required, project, set, add_library, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_minimum_required, project, set, add_library, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `project, set, add_library, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `farm-targets.cmake, farm-targets-extra.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallExportsAsPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, project, set, add_library, install`. Companion artifacts mentioned in-file: `farm-targets.cmake, farm-targets-extra.cmake`. File snapshot: cmake_minimum_required(VERSION 4.2) project(farm VERSION 1.2.3 COMPAT_VERSION 1.1.0) set(CMAKE_INSTALL_EXPORTS_AS_PACKAGE_INFO
