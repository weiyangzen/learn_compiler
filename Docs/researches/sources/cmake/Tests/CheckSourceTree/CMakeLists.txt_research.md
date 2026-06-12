# Research: sources/cmake/Tests/CheckSourceTree/CMakeLists.txt

## Purpose
defines the local CMake test fixture, including its targets, test registration, and the properties needed for the surrounding test harness.

## Important APIs/Data Structures
- `add_test()` is used directly in this file and drives the fixture behavior.
- `set_property()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_CMAKE_COMMAND}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${GIT_EXECUTABLE}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMake_SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_LIST_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- After configuring targets, the file registers one or more CTest entries that consume the produced artifacts.

## Dependencies
- The file sits beside related fixture inputs such as `check.cmake`.

## Integration Points
- The file integrates locally with its sibling `CMakeLists.txt` or test script, which determines when it is built, run, or inspected.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- The file itself is a build/test signal because it registers the tests that CTest will later enumerate or execute.

