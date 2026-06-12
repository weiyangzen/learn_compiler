# Research: sources/cmake/Tests/RunCMake/WorkingDirectory/RunCMakeTest.cmake

## Purpose
CTest-oriented driver for working-directory error handling. It exercises a missing `WORKING_DIRECTORY` and a deliberately malformed `--build-and-test` invocation where the build-directory argument points at a file path.

## Important APIs/Data Structures
Uses `include(RunCTest)` and `run_ctest` with raw command-line arguments passed through to CTest.

## Control Flow
The script launches two named test cases. `dirNotExist` runs a test whose working directory is known to be absent. `buildAndTestNoBuildDir` invokes CTest `--build-and-test` with a path that should not be treated as the default build directory.

## Dependencies
Depends on the shared `RunCTest` module, sibling scenario files, and the CTest command-line behavior being validated.

## Integration Points
Its named cases map to the checked-in expected stdout/stderr/result fixtures in the same directory.

## Risks
CTest diagnostics can change across versions, so the corresponding text fixtures may be brittle.

## Test/Build Signals
The family uses negative tests: success means the harness observed the expected failure modes without silently creating the wrong build directory.
