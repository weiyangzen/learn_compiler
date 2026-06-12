# Research: sources/cmake/Tests/RunCMake/CMakeListFileName/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It registers the case scripts, chooses whether configuration-only or configure-plus-build execution is required, and wires expected artifacts into the generic `RunCMake` test harness.

## Important APIs/Data Structures
Key commands: `include`, `block`, `set`, `run_cmake_with_options`, `file`, `endblock`. Important variables/properties: `RunCMake_TEST_NO_SOURCE_DIR`, `RunCMake_SOURCE_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_BINARY_DIR`.

## Control Flow
Execution is a linear registration pass over `run_cmake` calls, with each call delegating the actual configure run to the shared harness.

## Dependencies
This file depends on `include(RunCMake)`, the shared `RunCMake` test harness.

## Integration Points
This file is the integration seam between directory-local case scripts and the shared `RunCMake` module shipped with the CMake test suite. Related sibling artifacts: `CMakeLists.txt`.

## Risks
Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
Test execution is driven through `run_cmake_with_options`. Build-validation variants set `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, or explicit binary directories so configure and build signals can be checked together.
