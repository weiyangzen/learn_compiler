# Research: sources/cmake/Tests/RunCMake/FindMatlab/MatlabTest1.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindMatlab`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `enable_language`, `if`, `find_package`. Key variables: `Matlab_ROOT_DIR`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `Matlab REQUIRED COMPONENTS MX_LIBRARY`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindMatlab` rerun and root-detection scenarios; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
