# Research: sources/cmake/Tests/RunCMake/FindBoost/ModuleModeNotFound.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindBoost`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `include`. Key variables: `Boost_NO_BOOST_CMAKE`, `Boost_NO_SYSTEM_PATHS`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining.

## Dependencies
The file depends on `${CMAKE_CURRENT_SOURCE_DIR}/CommonNotFound.cmake`, `CommonNotFound.cmake`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
