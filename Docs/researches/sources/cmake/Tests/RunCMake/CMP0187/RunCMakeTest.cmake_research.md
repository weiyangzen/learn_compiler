# Research: sources/cmake/Tests/RunCMake/CMP0187/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It registers the case scripts, chooses whether configuration-only or configure-plus-build execution is required, and wires expected artifacts into the generic `RunCMake` test harness.

## Important APIs/Data Structures
Key commands: `include`, `block`, `set`, `run_cmake_with_options`, `if`, `run_cmake_command`, `endif`, `endblock`, `run_cmake`. Important variables/properties: `RunCMake_TEST_BINARY_DIR`, `RunCMake_BINARY_DIR`, `CMP0187`, `RunCMake_GENERATOR`, `RunCMake_TEST_NO_CLEAN`, `CMAKE_COMMAND`, `CMP0115`.

## Control Flow
Execution first configures cases with `run_cmake`/`run_cmake_with_options`, then selectively performs build steps with `run_cmake_command` to validate post-configure targets or generated files.

## Dependencies
This file depends on `include(RunCMake)`, the shared `RunCMake` test harness.

## Integration Points
This file is the integration seam between directory-local case scripts and the shared `RunCMake` module shipped with the CMake test suite. Related sibling artifacts: `CMakeLists.txt`.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
Test execution is driven through `run_cmake_with_options`, `run_cmake_command`, `run_cmake`. Build-validation variants set `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, or explicit binary directories so configure and build signals can be checked together.
