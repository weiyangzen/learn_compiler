# Research: sources/cmake/Tests/RunCMake/FindPython/android_toolchain.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Key variables: `CMAKE_SYSTEM_NAME`, `CMAKE_SYSTEM_VERSION`, `CMAKE_FIND_ROOT_PATH`, `CMAKE_FIND_ROOT_PATH_MODE_LIBRARY`, `CMAKE_FIND_ROOT_PATH_MODE_INCLUDE`.

## Control Flow
The script is procedural CMake: it sets variables, then performs a short sequence of configuration actions.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
