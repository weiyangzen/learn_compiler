# Research: sources/cmake/Tests/RunCMake/WorkingDirectory/buildAndTestNoBuildDir.cmake

## Purpose
Fixture CMake project for the malformed `--build-and-test` case. The comments make clear that reaching this configure step would actually mean the outer test failed.

## Important APIs/Data Structures
Uses `include(CTest)` and `add_test` to define a trivially passing test named `willPass`. The important state is not the test itself but the fact that this file should never be configured in the failure scenario.

## Control Flow
If configuration happens, it registers a test that touches `someFile.txt`. The outer harness then treats such success as evidence that CTest chose an unintended build directory.

## Dependencies
Depends on the `buildAndTestNoBuildDir` harness case in `RunCMakeTest.cmake` and its checker script.

## Integration Points
Paired with `buildAndTestNoBuildDir-check.cmake`, which asserts that the default binary directory was not created.

## Risks
The inverted success semantics can be confusing during maintenance: this file is expected to stay dormant in the passing test path.

## Test/Build Signals
If `CMakeCache.txt` appears in the default build tree, the companion check script marks the overall test as failed.
