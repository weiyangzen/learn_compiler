# Research: sources/cmake/Tests/RunCMake/CPackCommandLine/ProjectConfigRelative.cmake

File profile: CMake script; 2 lines / 77 characters.
Suite context: `CPackCommandLine`. RunCMake coverage for `cpack` command-line behavior, project config resolution, and multi-config flows.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `include()`, `set()`. Included modules: `CPack`. Representative data values: `project_config_example.cmake`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `CPack`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackCommandLine` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
