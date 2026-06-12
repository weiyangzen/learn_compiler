# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/ReferencesWronglyNamespacedTarget.cmake

## Purpose
This CMake script encodes a focused `InstallPackageInfo` test case. It uses commands such as `find_package, add_library, target_link_libraries, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `find_package, add_library, target_link_libraries, install`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `find_package` and continues through `add_library, target_link_libraries, install` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `find_package, add_library, target_link_libraries, install`. File snapshot: find_package( broken REQUIRED CONFIG NO_DEFAULT_PATH
