# Research: sources/cmake/Tests/RunCMake/CMakeDependentOption/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake driver. It registers the case scripts, chooses whether configuration-only or configure-plus-build execution is required, and wires expected artifacts into the generic `RunCMake` test harness.

## Important APIs/Data Structures
Key commands: `include`, `run_cmake_script`. Important variables/properties: `CMP0127`.

## Control Flow
Execution is a linear registration pass over `run_cmake_script` calls, each of which asks the shared harness to evaluate a script-mode case.

## Dependencies
This file depends on `include(RunCMake)`, the shared `RunCMake` test harness.

## Integration Points
This file is the integration seam between directory-local case scripts and the shared `RunCMake` module shipped with the CMake test suite.

## Risks
Any rename of case files or mismatch between case names and fixture names will break harness discovery.

## Test/Build Signals
Test execution is driven through `run_cmake_script`. Build-validation variants set `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, or explicit binary directories so configure and build signals can be checked together.
