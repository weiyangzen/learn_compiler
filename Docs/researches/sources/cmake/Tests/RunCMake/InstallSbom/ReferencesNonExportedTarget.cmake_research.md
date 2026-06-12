# Research: sources/cmake/Tests/RunCMake/InstallSbom/ReferencesNonExportedTarget.cmake

## Purpose
This CMake script encodes a focused `InstallSbom` test case. It uses commands such as `include, install` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `include, install`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `install` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/ReferencesNonExportedTarget.cmake`. Referenced companion files: `/../Sbom/ReferencesNonExportedTarget.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallSbom` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include, install`. Companion artifacts mentioned in-file: `/../Sbom/ReferencesNonExportedTarget.cmake`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/../Sbom/ReferencesNonExportedTarget.cmake) install(SBOM dog EXPORT dog DESTINATION .)
