# Research: sources/cmake/Tests/RunCMake/CPackConfig/Verbatim.cmake

File profile: CMake script; 5 lines / 126 characters.
Suite context: `CPackConfig`. RunCMake coverage for generated `CPackConfig.cmake` content, policy interactions, and value escaping.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `\\\\`, `a\`, `c`, `a\${NOTHING}b`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackConfig` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
