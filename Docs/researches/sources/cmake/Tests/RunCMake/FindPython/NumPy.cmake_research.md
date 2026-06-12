# Research: sources/cmake/Tests/RunCMake/FindPython/NumPy.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `enable_language`, `include`, `if`, `find_package`, `add_test`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, include chaining, target or test creation, conditional branching.

## Dependencies
The file depends on `CTest`, `Python2 REQUIRED COMPONENTS Interpreter Development NumPy`, `Python3 REQUIRED COMPONENTS Interpreter Development NumPy`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `ArtifactsInteractive.cmake`, `CustomFailureMessage.NumPy-stderr.txt`, `NumPy-CMP0201-NEW.cmake`, `NumPy-CMP0201-OLD.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: defines ctest-visible test cases; primary signal is whether package discovery succeeds and which variables/targets are set.
