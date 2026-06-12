# Research: sources/cmake/Tests/RunCMake/CPack/tests/PRE_POST_SCRIPTS/ExpectedFiles.cmake

File profile: CMake script; 19 lines / 546 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper declares the package artifacts or extracted payload members that the enclosing RunCMake scenario expects to exist. It acts as the baseline contract for later verification steps.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `/satu;/satu/CMakeLists.txt`, `/dua;/dua/CMakeLists.txt`, `zip`, `tar.gz`, `COMPONENT`, `2`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates with sibling `test.cmake` and `VerifyResult.cmake` files by defining the artifact names that the generated package set must satisfy.

## Risks
Hard-coded artifact names can become stale when generator naming rules change. Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
