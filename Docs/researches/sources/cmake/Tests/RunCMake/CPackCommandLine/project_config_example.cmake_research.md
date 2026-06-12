# Research: sources/cmake/Tests/RunCMake/CPackCommandLine/project_config_example.cmake

File profile: CMake script; 1 lines / 59 characters.
Suite context: `CPackCommandLine`. RunCMake coverage for `cpack` command-line behavior, project config resolution, and multi-config flows.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `message()`. Representative data values: `project_config_example.cmake is included`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CPackCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CPackCommandLine` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
