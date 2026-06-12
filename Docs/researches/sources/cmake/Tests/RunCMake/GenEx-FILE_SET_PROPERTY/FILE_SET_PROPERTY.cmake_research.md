# Research: sources/cmake/Tests/RunCMake/GenEx-FILE_SET_PROPERTY/FILE_SET_PROPERTY.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Helper definitions: `CHECK_VALUE`. Targets or imported targets mentioned: `foo`. Important CMake commands: `if`, `add_library`, `set_property`, `file`.

## Control Flow
The script is procedural CMake: it sets variables, then performs target or test creation, conditional branching. User-defined helpers such as `CHECK_VALUE` encapsulate repeated checks or setup.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with generator-expression validation through RunCMake; the generic `RunCMake` test driver; peer fixtures such as `FILE_SET_PROPERTY-check.cmake`, `RunCMakeTest.cmake`, `bad-TARGET-stderr.txt`, `bad-TARGET.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
