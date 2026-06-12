# Research: sources/cmake/Tests/RunCMake/CPack_NuGet/NuGetSymbol-cpack-NuGet-check.cmake

File profile: CMake script; 31 lines / 1361 characters.
Suite context: `CPack_NuGet`. RunCMake coverage for NuGet package and symbols package generation.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `file()`, `set()`, `string()`. Representative data values: `No nuspec file generated under ${RunCMake_TEST_BINARY_DIR}`, `${generated_nuspec}`, `^.*[^ ]+$`, `${CMAKE_CURRENT_LIST_DIR}/expected.nuspec`, `${actual_nuspec}`, `${expected_nuspec}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack_NuGet` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
