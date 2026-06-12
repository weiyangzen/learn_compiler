# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomCommand-build-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Key CMake commands: `foreach`, `if`, `set`, `return`, `endif`, `endforeach`.
- Important state variables: `RunCMake_TEST_FAILED`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `add_executable`, `return`, `add_test`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomTarget-build-check.cmake`.
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomCommand.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomCommandWithArg-build-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomCommandWithArg.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `CrosscompilingEmulator` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
