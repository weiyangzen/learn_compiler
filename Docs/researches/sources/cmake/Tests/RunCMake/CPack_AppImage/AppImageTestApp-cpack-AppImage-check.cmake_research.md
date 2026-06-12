# Research: sources/cmake/Tests/RunCMake/CPack_AppImage/AppImageTestApp-cpack-AppImage-check.cmake

File profile: CMake script; 3 lines / 149 characters.
Suite context: `CPack_AppImage`. RunCMake coverage for AppImage generator invocation and resulting package checks.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `${RunCMake_TEST_BINARY_DIR}/GeneratorTest-1.2.3-Linux.AppImage`, `AppImage package not generated`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack_AppImage` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
