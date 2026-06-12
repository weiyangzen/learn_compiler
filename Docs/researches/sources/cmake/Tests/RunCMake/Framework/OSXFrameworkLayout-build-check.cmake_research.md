# Research: sources/cmake/Tests/RunCMake/Framework/OSXFrameworkLayout-build-check.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Important CMake commands: `include`, `if`. Key variables: `RunCMake_TEST_FAILED`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining, conditional branching. It contains early-return paths that stop processing once a target already exists or a required variant/dependency is missing.

## Dependencies
The file depends on `"${RunCMake_TEST_BINARY_DIR}/FrameworkName.cmake"`, `${CMAKE_CURRENT_LIST_DIR}/FrameworkLayout-check-common.cmake`, `FrameworkLayout-check-common.cmake`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; the generic `RunCMake` test driver; peer files in the same scenario directory.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
