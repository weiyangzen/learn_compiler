# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/DependsMultipleCommon.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `add_library, target_link_libraries, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `add_library, target_link_libraries, install`. Key variables referenced: `NAMESPACE`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `target_link_libraries, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library, target_link_libraries, install`. Companion artifacts mentioned in-file: `foo.c`. File snapshot: add_library(foo foo.cxx) add_library(bar foo.cxx) target_link_libraries(bar foo)
