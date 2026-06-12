# Research: sources/cmake/Tests/RunCMake/FindPkgConfig/FindPkgConfig_SYSTEM_PATH.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPkgConfig`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`, `file`, `message`. Key variables: `PKGCONFIG_DIR`, `CMAKE_FIND_LIBRARY_PREFIXES`, `CMAKE_FIND_LIBRARY_SUFFIXES`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery.

## Dependencies
The file depends on `PkgConfig REQUIRED`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPkgConfig` environment, imported-target, and variable-query tests; the generic `RunCMake` test driver; peer fixtures such as `FindPkgConfig_SYSTEM_PATH-stdout.txt`, `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
