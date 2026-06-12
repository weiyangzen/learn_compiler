# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/TargetTypes.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `project, add_library, add_executable, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `project, add_library, add_executable, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `project` and continues through `add_library, add_executable, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo.c, test.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `project, add_library, add_executable, install`. Companion artifacts mentioned in-file: `foo.c, test.c`. File snapshot: project(TargetTypes CXX) add_library(foo-static STATIC foo.cxx) add_library(foo-shared SHARED foo.cxx)
