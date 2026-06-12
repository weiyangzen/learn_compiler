# Research: sources/cmake/Tests/RunCMake/GenEx-DEVICE_LINK/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake harness for `GenEx-DEVICE_LINK`. It sequences one or more `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or helper function invocations so the module under test is exercised under controlled inputs and expected outputs.

## Important APIs/Data Structures
Important CMake commands: `include`, `run_cmake`, `if`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining, RunCMake harness dispatch, conditional branching.

## Dependencies
The file depends on `RunCMake`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with generator-expression validation through RunCMake; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: the script is brittle to path-layout or naming changes because fixtures are intentionally minimal and tightly scoped.

## Test/Build Signals
Test and build signals: acts as the top-level dispatcher for one RunCMake directory; invoked by RunCMake and validated via stdout/stderr/result fixtures.
