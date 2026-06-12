# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomTarget-build-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Key CMake commands: `include`.
- Embedded file/fixture references: `/AddCustomCommand-build-check.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${CMAKE_CURRENT_LIST_DIR}/AddCustomCommand-build-check.cmake`.
- Touches sibling fixtures or expected-output files: `/AddCustomCommand-build-check.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `add_executable`, `return`, `add_test`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomTarget.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomTargetWithArg-build-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomTargetWithArg.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `CrosscompilingEmulator` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/AddCustomCommand-build-check.cmake) show which generated or source artifacts the test expects to exist.
