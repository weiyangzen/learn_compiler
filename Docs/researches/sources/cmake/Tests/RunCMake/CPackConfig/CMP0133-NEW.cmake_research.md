# Research: sources/cmake/Tests/RunCMake/CPackConfig/CMP0133-NEW.cmake

File profile: CMake script; 2 lines / 99 characters.
Suite context: `CPackConfig`. RunCMake coverage for generated `CPackConfig.cmake` content, policy interactions, and value escaping.

## Purpose
This policy-focused fixture configures values that should differ under OLD, NEW, or WARN behavior. Its purpose is to pin how generated CPack or CTest configuration responds to a specific policy state.

## Important APIs/Data Structures
Key commands: `cmake_policy()`, `set()`. Representative data values: `${CMAKE_CURRENT_LIST_DIR}/SLA.txt`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackConfig` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
Policy tests are brittle around version gating because defaults change as CMake evolves.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `cmake_policy()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
