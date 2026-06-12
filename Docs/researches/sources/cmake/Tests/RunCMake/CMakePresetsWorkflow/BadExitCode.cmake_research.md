# Research: sources/cmake/Tests/RunCMake/CMakePresetsWorkflow/BadExitCode.cmake

## Purpose
This CMake script implements the `BadExitCode` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`message`, `add_custom_target`, `enable_testing`, `add_test`, `include`), locally defined helper entry points (no locally defined functions/macros), and the scenario state carried in variables such as few persistent variables. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it materializes observable state through 1 target/build declaration(s), 1 `add_test` call(s).

## Dependencies
Dependencies are limited to the listed subset and center on included modules `CPack`; same-scenario fixtures `BadExitCode-result.txt`, `BadExitCode-stderr.txt`, `BadExitCode-stdout.txt`, `RunCMakeTest.cmake`, `check.cmake`.

## Integration Points
Integration points are the `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/CMakePresetsWorkflow` harness and the mirrored golden files for the same scenario.

## Risks
Risks include helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once; preset schema/version assumptions can break when parser rules or supported fields evolve.

## Test/Build Signals
## Test/build signals
`add_test` usage indicates CTest-visible assertions; diagnostic/status messages expose stable observable text; paired golden outputs define the expected result surface: `BadExitCode-result.txt`, `BadExitCode-stderr.txt`, `BadExitCode-stdout.txt`.
