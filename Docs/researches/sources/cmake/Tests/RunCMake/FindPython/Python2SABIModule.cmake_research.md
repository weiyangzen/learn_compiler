# Research: sources/cmake/Tests/RunCMake/FindPython/Python2SABIModule.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `enable_language`, `find_package`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery.

## Dependencies
The file depends on `Python2 REQUIRED COMPONENTS Interpreter Development.Module Development.SABIModule`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: the script is brittle to path-layout or naming changes because fixtures are intentionally minimal and tightly scoped.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
