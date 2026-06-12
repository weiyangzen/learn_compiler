# Research: sources/cmake/Tests/RunCMake/CPack/tests/PRE_POST_SCRIPTS/post.cmake

File profile: CMake script; 2 lines / 152 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `message()`. Representative data values: `The message from ${CMAKE_CURRENT_LIST_FILE} and generator ${CPACK_GENERATOR}`, `Built packages: ${CPACK_PACKAGE_FILES}`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPack` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
