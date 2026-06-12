# Research: sources/cmake/Tests/RunCMake/FindPython/Python3Embedded.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Targets or imported targets mentioned: `main3`. Important CMake commands: `enable_language`, `include`, `find_package`, `if`, `message`, `set_property`, `add_executable`, `add_test`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, include chaining, target or test creation, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `CTest`, `Python3 REQUIRED COMPONENTS Development.Embed`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: defines ctest-visible test cases; primary signal is whether package discovery succeeds and which variables/targets are set.
