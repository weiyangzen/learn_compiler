# Research: sources/cmake/Tests/RunCMake/CPackConfig/CMP0161-WARN-check.cmake

File profile: CMake script; 5 lines / 183 characters.
Suite context: `CPackConfig`. RunCMake coverage for generated `CPackConfig.cmake` content, policy interactions, and value escaping.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `include()`, `message()`. Included modules: `${RunCMake_SOURCE_DIR}/check.cmake`. Representative data values: `CPACK_PRODUCTBUILD_DOMANS was defined, but it should not have been`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `${RunCMake_SOURCE_DIR}/check.cmake`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes. Policy tests are brittle around version gating because defaults change as CMake evolves.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
