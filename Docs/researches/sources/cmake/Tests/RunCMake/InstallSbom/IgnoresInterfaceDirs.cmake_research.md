# Research: sources/cmake/Tests/RunCMake/InstallSbom/IgnoresInterfaceDirs.cmake

## Purpose
This CMake script encodes a focused `InstallSbom` test case. It uses commands such as `include, add_library, target_include_directories, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, add_library, target_include_directories, install`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `add_library, target_include_directories, install` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/Setup.cmake, CMakePackageConfigHelpers, GNUInstallDirs`. Referenced companion files: `/../Sbom/Setup.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallSbom` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include, add_library, target_include_directories, install`. Companion artifacts mentioned in-file: `/../Sbom/Setup.cmake`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/../Sbom/Setup.cmake) include(CMakePackageConfigHelpers) include(GNUInstallDirs)
