# Research: sources/cmake/Tests/RunCMake/Framework/FrameworkMultiConfigPostfix.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Targets or imported targets mentioned: `otherlib`. Important CMake commands: `enable_language`, `add_library`, `set_property`, `file`. Key variables: `CMAKE_FRAMEWORK_MULTI_CONFIG_POSTFIX_DEBUG`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY_DEBUG`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY_RELEASE`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY_DEBUG`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELEASE`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`.

## Control Flow
The script is procedural CMake: it sets variables, then performs target or test creation.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; the generic `RunCMake` test driver; peer fixtures such as `FrameworkMultiConfigPostfix-build-final-check.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
