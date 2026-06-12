# Research: sources/cmake/Tests/RunCMake/CPackInstallProperties/FilenameGenex.cmake

File profile: CMake script; 7 lines / 259 characters.
Suite context: `CPackInstallProperties`. RunCMake coverage for install-time CPack property propagation and generator-expression expansion.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `file()`, `set()`, `set_property()`. Representative data values: `$<TARGET_FILE_NAME:mytest>`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackInstallProperties` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, `set_property()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
