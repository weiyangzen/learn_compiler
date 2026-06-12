# Research: sources/cmake/Tests/RunCMake/CPack/tests/CUSTOM_NAMES/ExpectedFiles.cmake

## Purpose
This CMake script implements the `ExpectedFiles` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`set`, `if`, `string`, `elseif`, `endif`), locally defined helper entry points (no locally defined functions/macros), and the scenario state carried in variables such as `EXPECTED_FILES_COUNT`, `EXPECTED_FILES_NAME_GENERATOR_SPECIFIC_FORMAT`, `EXPECTED_FILE_1_COMPONENT`, `EXPECTED_FILE_CONTENT_1_LIST`, `EXPECTED_FILE_2_NAME`, `EXPECTED_FILE_CONTENT_2_LIST`, `EXPECTED_FILE_CONTENT_3_LIST`, `EXPECTED_FILE_3`, `EXPECTED_FILE_2`. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it gates behavior behind 1 conditional block(s).

## Dependencies
Dependencies are limited to the listed subset and center on directory-local RunCMake infrastructure and any generated build tree state.

## Integration Points
Integration points are the `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/CPack/tests/CUSTOM_NAMES` harness and the mirrored golden files for the same scenario.

## Risks
Risks include conditioned behavior can silently reduce coverage on unsupported platforms or generators; packager availability and host tool differences can cause false negatives despite correct scripting.

## Test/Build Signals
## Test/build signals
the file serves as declarative input to the surrounding RunCMake driver.
