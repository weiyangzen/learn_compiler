# Research: sources/cmake/Tests/RunCMake/CPackInstallProperties/PerConfigValue.cmake

File profile: CMake script; 14 lines / 482 characters.
Suite context: `CPackInstallProperties`. RunCMake coverage for install-time CPack property propagation and generator-expression expansion.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `file()`, `set()`, `set_property()`, `string()`. Representative data values: `$<CONFIG>`, `$<TARGET_FILE_NAME:mytest>`.

## Control Flow
It iterates over components or expected files with `foreach()` loops.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackInstallProperties` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, `set_property()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
