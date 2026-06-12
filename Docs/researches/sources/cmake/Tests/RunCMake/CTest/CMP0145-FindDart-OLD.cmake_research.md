# Research: sources/cmake/Tests/RunCMake/CTest/CMP0145-FindDart-OLD.cmake

File profile: CMake script; 7 lines / 162 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This policy-focused fixture configures values that should differ under OLD, NEW, or WARN behavior. Its purpose is to pin how generated CPack or CTest configuration responds to a specific policy state.

## Important APIs/Data Structures
Key commands: `cmake_policy()`, `include()`, `message()`, `set()`. Included modules: `FindDart`. Representative data values: `FindDart.cmake not included`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `FindDart`.

## Integration Points
It integrates through the `CTest` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
Policy tests are brittle around version gating because defaults change as CMake evolves.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `cmake_policy()`, `include()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
