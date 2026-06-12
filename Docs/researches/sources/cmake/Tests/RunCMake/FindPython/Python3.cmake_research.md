# Research: sources/cmake/Tests/RunCMake/FindPython/Python3.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindPython`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `enable_language`, `include`, `find_package`, `if`, `message`, `add_test`, `foreach`. Key variables: `Python3_ARTIFACTS_PREFIX`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, include chaining, target or test creation, iteration over variants or cases, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `CTest`, `Python3 2 QUIET`, `Python3 REQUIRED COMPONENTS Interpreter Development`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindPython*` component, ABI, virtualenv, and cross-compiling tests; the generic `RunCMake` test driver; peer fixtures such as `ArtifactsInteractive.cmake`, `CrossCompiling-CMP0190-NEW.Python3-stderr.txt`, `CustomFailureMessage.Include-stderr.txt`, `CustomFailureMessage.Interpreter-stderr.txt`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: defines ctest-visible test cases; primary signal is whether package discovery succeeds and which variables/targets are set.
