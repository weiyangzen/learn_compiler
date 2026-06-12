# Research: sources/cmake/Tests/RunCMake/ExportCompileCommands/BeforeProject-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for compile_commands.json generation, custom rules, and target property coverage. Representative cases: BeforeProject, CustomCompileRule, Properties, PropertiesGenerateCommand.

## Important APIs/Data Structures
- Key CMake commands: `if`, `set`, `return`, `endif`.
- Important state variables: `RunCMake_TEST_FAILED`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `if`, `endif`, `set`, `add_library`, `message`, `string`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExportCompileCommands/BeforeProject.cmake`, `sources/cmake/Tests/RunCMake/ExportCompileCommands/BeforeProjectBEFORE.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExportCompileCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
