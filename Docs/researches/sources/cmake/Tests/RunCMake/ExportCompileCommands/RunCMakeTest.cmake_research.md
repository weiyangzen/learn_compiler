# Research: sources/cmake/Tests/RunCMake/ExportCompileCommands/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for compile_commands.json generation, custom rules, and target property coverage. Representative cases: BeforeProject, CustomCompileRule, Properties, PropertiesGenerateCommand.

## Important APIs/Data Structures
- Key CMake commands: `include`, `if`, `set`, `else`, `endif`, `run_cmake_with_options`, `run_cmake`.
- Important state variables: `RunCMake_TEST_OPTIONS`.
- Embedded file/fixture references: `BeforeProjectBEFORE.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Touches sibling fixtures or expected-output files: `BeforeProjectBEFORE.cmake`.
- Depends on suite-level command patterns such as `if`, `endif`, `set`, `add_library`, `message`, `string`.

## Integration Points
- Lives under the `ExportCompileCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The file is exercised directly by the `RunCMake` harness during configure-time testing.
- Local fixture references (BeforeProjectBEFORE.cmake) show which generated or source artifacts the test expects to exist.
