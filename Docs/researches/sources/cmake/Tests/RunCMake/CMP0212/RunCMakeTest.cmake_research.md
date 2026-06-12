# Research: sources/cmake/Tests/RunCMake/CMP0212/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It registers the case scripts, chooses whether configuration-only or configure-plus-build execution is required, and wires expected artifacts into the generic `RunCMake` test harness.

## Important APIs/Data Structures
Key commands: `include`, `function`, `set`, `run_cmake`, `run_cmake_command`, `endfunction`, `run_cmake_case_cmp0212`. Important variables/properties: `RunCMake_TEST_BINARY_DIR`, `RunCMake_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, `CMAKE_COMMAND`, `CMP0212`. Defined helpers: `run_cmake_case_cmp0212`.

## Control Flow
Execution first configures cases with `run_cmake`/`run_cmake_with_options`, then selectively performs build steps with `run_cmake_command` to validate post-configure targets or generated files.

## Dependencies
This file depends on `include(RunCMake)`, the shared `RunCMake` test harness.

## Integration Points
This file is the integration seam between directory-local case scripts and the shared `RunCMake` module shipped with the CMake test suite. Related sibling artifacts: `CMakeLists.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
Test execution is driven through `run_cmake`, `run_cmake_command`. Build-validation variants set `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, or explicit binary directories so configure and build signals can be checked together.
