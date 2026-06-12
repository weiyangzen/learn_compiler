# Research: sources/cmake/Tests/RunCMake/FindPkgConfig/RunCMakeTest.cmake

## Purpose
This file is the directory-level RunCMake harness for `FindPkgConfig`. It sequences one or more `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or helper function invocations so the module under test is exercised under controlled inputs and expected outputs.

## Important APIs/Data Structures
Important CMake commands: `include`, `run_cmake`, `if`, `find_package`, `file`, `execute_process`. Key variables: `PKG_CONFIG_PATH_SAVED`, `PKG_CONFIG_DONT_SUPPORT_SPACES_IN_PATH`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, include chaining, RunCMake harness dispatch, subprocess execution, conditional branching.

## Dependencies
The file depends on `RunCMake`, `PkgConfig`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPkgConfig` environment, imported-target, and variable-query tests; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: acts as the top-level dispatcher for one RunCMake directory; invoked by RunCMake and validated via stdout/stderr/result fixtures; primary signal is whether package discovery succeeds and which variables/targets are set.
