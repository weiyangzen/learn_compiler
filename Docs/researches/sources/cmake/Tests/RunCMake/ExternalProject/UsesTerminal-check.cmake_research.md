# Research: sources/cmake/Tests/RunCMake/ExternalProject/UsesTerminal-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Helper entry points: `CheckNinjaStep`, `CheckNinjaTarget`.
- Key CMake commands: `macro`, `if`, `set`, `return`, `endif`, `else`, `endmacro`, `CheckNinjaStep`, `execute_process`, `file`.
- Important state variables: `RunCMake_TEST_FAILED`, `_build_file`, `_target_check_macro`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExternalProject/UsesTerminal.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
