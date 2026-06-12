# Research: sources/cmake/Tests/RunCMake/CPackCommandLine/MultiConfig.cmake

File profile: CMake script; 9 lines / 189 characters.
Suite context: `CPackCommandLine`. RunCMake coverage for `cpack` command-line behavior, project config resolution, and multi-config flows.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `include()`, `install()`, `set_property()`. Included modules: `CPack`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `CPack`.

## Integration Points
It integrates through the `CPackCommandLine` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `install()`, `set_property()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
