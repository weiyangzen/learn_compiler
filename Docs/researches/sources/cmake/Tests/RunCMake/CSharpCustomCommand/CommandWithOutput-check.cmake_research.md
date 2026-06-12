# Research: sources/cmake/Tests/RunCMake/CSharpCustomCommand/CommandWithOutput-check.cmake

File profile: CMake script; 21 lines / 811 characters.
Suite context: `CSharpCustomCommand`. RunCMake coverage for custom commands and outputs in C# targets.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `message()`, `set()`. Representative data values: `checking generation (${srcName} does not exist)`, `${generatedFileName}`, `file \`, ` should not exist`, `checking build 1 (generate ${srcName})`, `${actual_stdout}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CSharpCustomCommand` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
