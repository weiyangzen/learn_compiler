# Research: sources/cmake/Tests/RunCMake/target_compile_definitions/RunCMakeTest.cmake

## Purpose
Harness for `target_compile_definitions(...)` edge cases including empty keyword sections, unknown imported targets, and leading `-D` normalization.

## Important APIs/Data Structures
Uses `run_cmake(...)` for configure-time checks and a small `run_cmake_build(...)` macro to build the normalization scenario in a preserved binary tree.

## Control Flow
The script dispatches diagnostic tests first, defines a helper to build one configured tree, then runs and builds `remove_leading_minusD` to inspect produced definitions.

## Dependencies
Depends on `RunCMake`, sibling test scripts, and the associated source file compiled during the build-backed scenario.

## Integration Points
Connects `target_compile_definitions(...)` regression scripts to both configure diagnostics and at least one end-to-end build verification.

## Risks
Only one path performs a real build, so some regressions remain visible mainly through configure-time diagnostics.

## Test/Build Signals
Moderate build signal supplemented by explicit error-fixture checks.
