# Research: sources/cmake/Tests/RunCMake/CTestCommandExpandLists/compare_options.cmake

File profile: CMake script; 14 lines / 372 characters.
Suite context: `CTestCommandExpandLists`. RunCMake coverage for `COMMAND_EXPAND_LISTS` behavior in `add_test()`.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `message()`, `set()`. Representative data values: `${A${n}ARG}`, `${B${n}ARG}`, `\`, `${aargs}`, `${bargs}`, `COMPARE_OPTIONS: \n\t${aargs} != \n\t${bargs}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops.

## Dependencies
The main dependency is the surrounding `CTestCommandExpandLists` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CTestCommandExpandLists` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
