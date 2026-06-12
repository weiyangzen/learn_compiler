# Research: sources/cmake/Tests/RunCMake/CPack_WIX/4-AppWiX-perUser-cpack-WIX-check.cmake

File profile: CMake script; 1 lines / 57 characters.
Suite context: `CPack_WIX`. RunCMake coverage for WiX installer generation, per-user mode, and version-specific output.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `include()`. Included modules: `${RunCMake_SOURCE_DIR}/cpack-check-common.cmake`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `${RunCMake_SOURCE_DIR}/cpack-check-common.cmake`.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
