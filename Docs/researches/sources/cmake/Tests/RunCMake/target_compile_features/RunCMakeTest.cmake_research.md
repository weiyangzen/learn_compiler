# Research: sources/cmake/Tests/RunCMake/target_compile_features/RunCMakeTest.cmake

## Purpose
Dispatcher for `target_compile_features(...)` argument validation and language-feature matching regressions.

## Important APIs/Data Structures
Uses `include(RunCMake)` and a flat sequence of `run_cmake(...)` invocations for alias, utility, imported-target, and feature-matching scenarios.

## Control Flow
Loads the shared harness and executes each scenario by basename in order, relying on sibling fixtures for expected configure success or failure.

## Dependencies
Depends on the shared RunCMake module plus sibling case scripts and expected result/stderr files.

## Integration Points
Binds individual feature-validation scripts into one suite entry point for the broader RunCMake test driver.

## Risks
The suite is configure-heavy rather than build-heavy, so regressions in emitted diagnostics are the main signal and can be brittle to wording changes.

## Test/Build Signals
Strong diagnostic regression signal for feature validation and imported/alias target handling.
