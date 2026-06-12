# Research: sources/cmake/Tests/RunCMake/FindBoost/LegacyVars.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindBoost`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`, `foreach`, `message`, `if`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, iteration over variants or cases, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `Boost 1.70 COMPONENTS date_time python37 mpi_python2`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer fixtures such as `LegacyVars-LowercaseTargetPrefix.cmake`, `LegacyVars-NoHeaderTarget.cmake`, `LegacyVars-TargetsDefined.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
