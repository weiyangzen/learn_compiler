# Research: sources/cmake/Tests/RunCMake/CPack/tests/LONG_FILENAMES/test.cmake

File profile: CMake script; 13 lines / 422 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This script is the per-scenario input fixture. It sets CPack or CTest variables, declares install/test metadata, and drives the exact behavior the enclosing package test is meant to cover.

## Important APIs/Data Structures
Key commands: `file()`, `install()`, `set()`. Representative data values: `DEB`, `DEB-DEFAULT`, `gnutar`, `${LONG_FILENAME}`, `long_filename_test`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This file plugs into the generic CPack test harness as the scenario-specific input fragment. The harness injects generator variables and then packages the declared install tree.

## Risks
Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `install()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
