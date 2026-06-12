# Research: sources/cmake/Tests/RunCMake/FindBoost/CommonNotFound.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindBoost`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`. Key variables: `CMAKE_FIND_USE_CMAKE_PATH`, `CMAKE_FIND_USE_CMAKE_ENVIRONMENT_PATH`, `CMAKE_FIND_USE_CMAKE_SYSTEM_PATH`, `CMAKE_FIND_USE_SYSTEM_ENVIRONMENT_PATH`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery.

## Dependencies
The file depends on `Boost 1.80 COMPONENTS timer foobar`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer fixtures such as `ConfigModeNotFound.cmake`, `ModuleModeNotFound.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
