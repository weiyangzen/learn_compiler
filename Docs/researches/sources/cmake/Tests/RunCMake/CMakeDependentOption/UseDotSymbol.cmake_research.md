# Research: sources/cmake/Tests/RunCMake/CMakeDependentOption/UseDotSymbol.cmake

## Purpose
This CMake file provides supporting test logic for the surrounding RunCMake suite.

## Important APIs/Data Structures
Key commands: `include`, `cmake_dependent_option`, `message`. Important variables/properties: `USE_FOO`, `CMAKE_VERSION`.

## Control Flow
Top-level execution includes helper or case files and then continues with assertions in the current directory scope unless `NO_POLICY_SCOPE` or explicit scoping changes that behavior.

## Dependencies
This file depends on `include(CMakeDependentOption)`, the `CMakeDependentOption` module.

## Integration Points
The file integrates with sibling fixtures and the directory `RunCMakeTest.cmake` driver rather than with production build logic. Related sibling artifacts: `UseDotSymbol-stdout.txt`.

## Risks
The main risk is semantic drift between the small test input and the broader behavior of the CMake feature it is trying to pin down.

## Test/Build Signals
The test/build signals for this file are recorded by sibling fixtures `UseDotSymbol-stdout.txt`, which capture the expected configure, build, stdout, stderr, or result-code outcome.
