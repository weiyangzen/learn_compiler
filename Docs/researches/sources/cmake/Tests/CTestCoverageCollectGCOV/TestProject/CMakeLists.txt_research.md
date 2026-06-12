# Research: sources/cmake/Tests/CTestCoverageCollectGCOV/TestProject/CMakeLists.txt

## Purpose
defines a CTest-focused fixture that configures executables and tests to exercise scheduler, dependency, error, or reporting behavior.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `set_property()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `add_custom_command()` is used directly in this file and drives the fixture behavior.
- `add_test()` is used directly in this file and drives the fixture behavior.
- `${SOURCES}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${MYEXECUTABLE_INFO_FILE}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- After configuring targets, the file registers one or more CTest entries that consume the produced artifacts.
- Custom commands add an extra build-time phase before the test harness inspects outputs.

## Dependencies
- Includes `CTest` from CMake’s module path or the local fixture tree.
- References sibling or external path `${CMAKE_CURRENT_BINARY_DIR}/myexecutable_info.cmake` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/fake_compile_time_gcno.cmake` as an input artifact.
- References sibling or external path `-DTARGETDIR=${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/myexecutable.dir` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/fake_run_time_gcda.cmake` as an input artifact.
- The file sits beside related fixture inputs such as `fake_compile_time_gcno.cmake`, `fake_run_time_gcda.cmake`, `main.cpp`, `uncovered2.cpp`.

## Integration Points
- The post-build and test-time helper scripts intentionally manufacture coverage artifacts so higher-level GCOV collection tests can run deterministically.
- This file feeds CTest behavior directly, either as configured test content or as a helper script used during dashboard-style execution.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- The file itself is a build/test signal because it registers the tests that CTest will later enumerate or execute.
- Successful target generation and compilation are part of the expected pass condition for this fixture.

