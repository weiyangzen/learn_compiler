# Research: sources/cmake/Tests/RunCMake/GenEx-COMPILE_LANG_AND_ID/add_custom_target.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
The file is mostly declarative and relies on standard CMake commands plus a small set of scenario variables rather than defining reusable APIs.

## Control Flow
The script is procedural CMake: it sets variables, then performs a short sequence of configuration actions.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with generator-expression validation through RunCMake; the generic `RunCMake` test driver; peer fixtures such as `ImportedFrameworkTest.cmake`, `RunCMakeTest.cmake`, `TARGET_PROPERTY.cmake`, `add_custom_command.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
