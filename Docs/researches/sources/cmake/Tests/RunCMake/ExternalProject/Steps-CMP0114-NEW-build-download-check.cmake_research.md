# Research: sources/cmake/Tests/RunCMake/ExternalProject/Steps-CMP0114-NEW-build-download-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `check_steps_missing`, `check_steps_present`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
