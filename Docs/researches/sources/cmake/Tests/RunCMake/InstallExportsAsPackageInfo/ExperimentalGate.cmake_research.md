# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/ExperimentalGate.cmake

## Purpose
This CMake script encodes a focused `InstallExportsAsPackageInfo` test case. It uses commands such as `unset, set, add_library, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `unset, set, add_library, install`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `unset` and continues through `set, add_library, install` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `foo-targets.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallExportsAsPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `unset, set, add_library, install`. Companion artifacts mentioned in-file: `foo-targets.cmake`. File snapshot: unset(CMAKE_EXPERIMENTAL_MAPPED_PACKAGE_INFO) set(CMAKE_INSTALL_EXPORTS_AS_PACKAGE_INFO foo:) add_library(foo INTERFACE)
