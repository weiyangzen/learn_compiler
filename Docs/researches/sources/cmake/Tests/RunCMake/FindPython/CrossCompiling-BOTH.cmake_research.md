# Research: sources/cmake/Tests/RunCMake/FindPython/CrossCompiling-BOTH.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `cmake_policy`, `enable_language`, `find_package`, `file`, `execute_process`. Key variables: `CMAKE_CROSSCOMPILING`, `CMAKE_CROSSCOMPILING_EMULATOR`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, subprocess execution.

## Dependencies
The file depends on `${PYTHON} ${Python_REQUESTED_VERSION} REQUIRED COMPONENTS Interpreter`, `${PYTHON} ${Python_REQUESTED_VERSION} REQUIRED COMPONENTS Interpreter Development`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
