# Research: sources/cmake/Tests/RunCMake/Framework/FrameworkConsumption.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Targets or imported targets mentioned: `Gui`, `app`, `Gui2`, `app2`, `Consumer`. Important CMake commands: `enable_language`, `add_library`, `set_target_properties`, `add_executable`. Key variables: `CMAKE_INSTALL_PREFIX`.

## Control Flow
The script is procedural CMake: it sets variables, then performs target or test creation.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; the generic `RunCMake` test driver; peer fixtures such as `ImportedFrameworkConsumption.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
