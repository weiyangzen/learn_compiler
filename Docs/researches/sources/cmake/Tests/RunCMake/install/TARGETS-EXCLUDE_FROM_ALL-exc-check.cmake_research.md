# Research: sources/cmake/Tests/RunCMake/install/TARGETS-EXCLUDE_FROM_ALL-exc-check.cmake

## Purpose
This script is a post-action verifier for the `TARGETS-EXCLUDE_FROM_ALL-exc-check` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `check_installed()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `check_installed()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-EXCLUDE_FROM_ALL-all-check.cmake`, `TARGETS-EXCLUDE_FROM_ALL-uns-check.cmake`, `TARGETS-EXCLUDE_FROM_ALL.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-EXCLUDE_FROM_ALL-all-check.cmake`, `TARGETS-EXCLUDE_FROM_ALL-uns-check.cmake`.
