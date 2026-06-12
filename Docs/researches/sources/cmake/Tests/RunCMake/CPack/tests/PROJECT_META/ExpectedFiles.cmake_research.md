# Research: sources/cmake/Tests/RunCMake/CPack/tests/PROJECT_META/ExpectedFiles.cmake

File profile: CMake script; 9 lines / 324 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper declares the package artifacts or extracted payload members that the enclosing RunCMake scenario expects to exist. It acts as the baseline contract for later verification steps.

## Important APIs/Data Structures
Key commands: `message()`, `set()`. Representative data values: `project_meta-1.2.3*.deb`, `project_meta-1.2.3*.rpm`, `Unexpected CPack generator`, `1`, `/foo;/foo/CMakeLists.txt`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates with sibling `test.cmake` and `VerifyResult.cmake` files by defining the artifact names that the generated package set must satisfy.

## Risks
Hard-coded artifact names can become stale when generator naming rules change. Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
