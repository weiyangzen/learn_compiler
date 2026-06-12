# Research: sources/cmake/Tests/RunCMake/CTest/CMP0145-FindDart-NEW.cmake

File profile: CMake script; 2 lines / 48 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This policy-focused fixture configures values that should differ under OLD, NEW, or WARN behavior. Its purpose is to pin how generated CPack or CTest configuration responds to a specific policy state.

## Important APIs/Data Structures
Key commands: `cmake_policy()`, `include()`. Included modules: `FindDart`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `FindDart`.

## Integration Points
It integrates through the `CTest` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
Policy tests are brittle around version gating because defaults change as CMake evolves.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `cmake_policy()`, `include()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
