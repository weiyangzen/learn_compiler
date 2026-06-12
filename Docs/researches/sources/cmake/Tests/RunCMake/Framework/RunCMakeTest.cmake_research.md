# Research: sources/cmake/Tests/RunCMake/Framework/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake harness for `Framework`. It sequences one or more `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or helper function invocations so the module under test is exercised under controlled inputs and expected outputs.

## Important APIs/Data Structures
Helper definitions: `framework_layout_test`, `framework_type_test`, `framework_multi_config_postfix_test`, `imported_framework_test`, `framework_system_include_test`, `framework_consumption`. Important CMake commands: `include`, `run_cmake`, `file`, `run_cmake_command`, `if`. Key variables: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OPTIONS`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining, RunCMake harness dispatch, conditional branching. User-defined helpers such as `framework_layout_test`, `framework_type_test`, `framework_multi_config_postfix_test`, `imported_framework_test`, `framework_system_include_test`, `framework_consumption` encapsulate repeated checks or setup.

## Dependencies
The file depends on `RunCMake`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: acts as the top-level dispatcher for one RunCMake directory; invoked by RunCMake and validated via stdout/stderr/result fixtures.
