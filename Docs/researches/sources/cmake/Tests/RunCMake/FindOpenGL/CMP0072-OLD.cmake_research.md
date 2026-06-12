# Research: sources/cmake/Tests/RunCMake/FindOpenGL/CMP0072-OLD.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindOpenGL`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `cmake_policy`, `include`.

## Control Flow
The script is procedural CMake: it sets variables, then performs include chaining.

## Dependencies
The file depends on `CMP0072-common.cmake`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindOpenGL` policy `CMP0072` behavior checks; the generic `RunCMake` test driver; peer fixtures such as `CMP0072-OLD-stderr.txt`, `RunCMakeTest.cmake`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
