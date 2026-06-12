# Research: sources/cmake/Tests/RunCMake/ExternalProject/CMAKE_CACHE_DEFAULT_ARGS-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `return`, `endif`, `file`.
- Important state variables: `_cache_file`, `RunCMake_TEST_FAILED`.
- Embedded file/fixture references: `/tmp/FOO-cache-Debug.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `/tmp/FOO-cache-Debug.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExternalProject/CMAKE_CACHE_DEFAULT_ARGS.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/tmp/FOO-cache-Debug.cmake) show which generated or source artifacts the test expects to exist.
