# Research: sources/cmake/Tests/CTestTestBadExe/CMakeLists.txt

## Purpose
defines a CTest-focused fixture that configures executables and tests to exercise scheduler, dependency, error, or reporting behavior.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `configure_file()` is used directly in this file and drives the fixture behavior.
- `add_test()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_CURRENT_SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- After configuring targets, the file registers one or more CTest entries that consume the produced artifacts.

## Dependencies
- Includes `CTest` from CMake’s module path or the local fixture tree.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/notAnExe.txt` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_BINARY_DIR}/notAnExe.txt` as an input artifact.
- The file sits beside related fixture inputs such as `CTestConfig.cmake`, `notAnExe.txt`, `test.cmake.in`.

## Integration Points
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- The file itself is a build/test signal because it registers the tests that CTest will later enumerate or execute.

