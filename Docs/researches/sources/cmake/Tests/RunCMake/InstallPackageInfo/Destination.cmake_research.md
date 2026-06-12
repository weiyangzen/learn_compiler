# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/Destination.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `cmake_path, set, add_library, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `cmake_path, set, add_library, install`. Key variables referenced: `out_dir`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_path` and continues through `set, add_library, install` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `cmake_path, set, add_library, install`. File snapshot: cmake_path(GET CMAKE_BINARY_DIR PARENT_PATH out_dir) set(CMAKE_PREFIX_PATH "${out_dir}/install") set(CMAKE_INSTALL_PREFIX "${out_dir}/install")
