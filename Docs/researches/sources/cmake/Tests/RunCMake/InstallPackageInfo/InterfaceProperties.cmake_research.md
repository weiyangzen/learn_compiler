# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/InterfaceProperties.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `add_library, target_compile_features, target_compile_options, target_compile_definitions, target_include_directories` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_library, target_compile_features, target_compile_options, target_compile_definitions, target_include_directories, target_link_directories, target_link_options, target_link_libraries`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `target_compile_features, target_compile_options, target_compile_definitions, target_include_directories, target_link_directories` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library, target_compile_features, target_compile_options, target_compile_definitions, target_include_directories, target_link_directories`. File snapshot: add_library(foo INTERFACE) target_compile_features(foo INTERFACE c_std_17 cxx_std_23) target_compile_options(foo INTERFACE -ffast-math)
