# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/DependsMultipleDifferentSets.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `project, include, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `project, include, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `project` and continues through `include, install` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `DependsMultipleCommon.cmake`. Referenced companion files: `DependsMultipleCommon.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `project, include, install`. Companion artifacts mentioned in-file: `DependsMultipleCommon.cmake`. File snapshot: project(DependsMultipleDifferentSets CXX) include(DependsMultipleCommon.cmake) install(TARGETS foo EXPORT foo-alt)
