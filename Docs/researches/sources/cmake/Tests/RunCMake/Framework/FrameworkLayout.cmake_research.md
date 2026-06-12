# Research: sources/cmake/Tests/RunCMake/Framework/FrameworkLayout.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Targets or imported targets mentioned: `Framework`. Important CMake commands: `enable_language`, `add_library`, `if`, `set_target_properties`, `file`. Key variables: `CMAKE_CONFIGURATION_TYPES`.

## Control Flow
The script is procedural CMake: it sets variables, then performs target or test creation, conditional branching.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; the generic `RunCMake` test driver; peer fixtures such as `OSXFrameworkLayout-build-check.cmake`, `RunCMakeTest.cmake`, `iOSFrameworkLayout-build-check.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
