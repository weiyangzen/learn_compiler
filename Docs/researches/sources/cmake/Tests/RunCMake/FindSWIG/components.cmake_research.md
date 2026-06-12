# Research: sources/cmake/Tests/RunCMake/FindSWIG/components.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindSWIG`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`, `message`, `foreach`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, iteration over variants or cases.

## Dependencies
The file depends on `SWIG REQUIRED COMPONENTS java OPTIONAL_COMPONENTS python PERL`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with the generic `RunCMake` test driver; peer fixtures such as `CommonResults-stdout.txt`, `LegacyVars-LowercaseTargetPrefix-stdout.txt`, `LegacyVars-TargetsDefined-stdout.txt`, `MissingTarget-stdout.txt`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
