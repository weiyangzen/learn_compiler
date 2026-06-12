# Research: sources/cmake/Tests/RunCMake/FindPython/raise-error.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `message`.

## Control Flow
The script is procedural CMake: it sets variables, then performs a short sequence of configuration actions. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `CrossCompiling-HOST.cmake`.

## Risks
Key risks: small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
