# Research: sources/cmake/Tests/RunCMake/FindPython/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake harness for `FindPython`. It sequences one or more `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or helper function invocations so the module under test is exercised under controlled inputs and expected outputs.

## Important APIs/Data Structures
Helper definitions: `run_python`, `run_python_with_virtualenv`, `required_artifacts_check`, `required_artifacts`, `custom_failure_message_check`. Important CMake commands: `include`, `if`, `message`, `file`, `run_cmake_with_options`, `run_cmake`, `run_cmake_command`, `foreach`. Key variables: `Python_BUILD_TYPE`, `RunCMake_TEST_VARIANT_DESCRIPTION`, `RunCMake_TEST_EXPECT_RESULT`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining, RunCMake harness dispatch, iteration over variants or cases, conditional branching. User-defined helpers such as `run_python`, `run_python_with_virtualenv`, `required_artifacts_check`, `required_artifacts`, `custom_failure_message_check` encapsulate repeated checks or setup. It contains early-return paths that stop processing once a target already exists or a required variant/dependency is missing. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `RunCMake`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: acts as the top-level dispatcher for one RunCMake directory; invoked by RunCMake and validated via stdout/stderr/result fixtures.
