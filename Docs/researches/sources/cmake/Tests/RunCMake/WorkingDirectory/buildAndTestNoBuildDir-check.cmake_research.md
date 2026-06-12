# Research: sources/cmake/Tests/RunCMake/WorkingDirectory/buildAndTestNoBuildDir-check.cmake

## Purpose
Post-run assertion for the malformed `--build-and-test` scenario. It verifies that CTest did not fall back to the default `RunCMake_TEST_BINARY_DIR`.

## Important APIs/Data Structures
Uses a single `if(EXISTS ...)` check and reports failures through `RunCMake_TEST_FAILED`.

## Control Flow
The script inspects the default build directory for `CMakeCache.txt` and fails if it finds one.

## Dependencies
Depends on `RunCMake_TEST_BINARY_DIR` from the harness and on the surrounding scenario producing no real configure tree in the default location.

## Integration Points
Consumed by the RunCTest/RunCMake validation path for the `buildAndTestNoBuildDir` case.

## Risks
Very small local risk; the main coupling is the exact directory chosen by the harness.

## Test/Build Signals
Presence of `CMakeCache.txt` is the sole failure signal.
