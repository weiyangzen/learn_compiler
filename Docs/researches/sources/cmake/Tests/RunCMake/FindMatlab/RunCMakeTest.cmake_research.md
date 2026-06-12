# Research: sources/cmake/Tests/RunCMake/FindMatlab/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake harness for `FindMatlab`. It sequences one or more `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or helper function invocations so the module under test is exercised under controlled inputs and expected outputs.

## Important APIs/Data Structures
Important CMake commands: `include`, `if`, `message`, `run_cmake`, `file`, `execute_process`, `run_cmake_command`. Key variables: `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `Matlab_ROOT_DIR_correct`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining, RunCMake harness dispatch, subprocess execution, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `RunCMake`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindMatlab` rerun and root-detection scenarios; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: acts as the top-level dispatcher for one RunCMake directory; invoked by RunCMake and validated via stdout/stderr/result fixtures.
