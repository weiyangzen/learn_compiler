# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/ExperimentalWarning.cmake

## Purpose
This CMake script encodes a focused `InstallExportsAsPackageInfo` test case. It uses commands such as `set, unset, add_library, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `set, unset, add_library, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `unset, add_library, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo-targets.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallExportsAsPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, unset, add_library, install`. Companion artifacts mentioned in-file: `foo-targets.cmake`. File snapshot: set( CMAKE_EXPERIMENTAL_MAPPED_PACKAGE_INFO "ababa1b5-7099-495f-a9cd-e22d38f274f2"
