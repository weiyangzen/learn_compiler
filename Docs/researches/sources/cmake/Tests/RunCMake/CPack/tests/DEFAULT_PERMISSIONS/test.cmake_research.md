# Research: sources/cmake/Tests/RunCMake/CPack/tests/DEFAULT_PERMISSIONS/test.cmake

File profile: CMake script; 34 lines / 888 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `install()`, `set()`. Representative data values: `CMAKE_var_set`, `both_set`, `invalid_CMAKE_var`, `INVALID`, `CPACK_var_set`, `invalid_CPACK_var`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `install()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
