# Research: sources/cmake/Tests/RunCMake/ExportCompileCommands/Properties.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for compile_commands.json generation, custom rules, and target property coverage. Representative cases: BeforeProject, CustomCompileRule, Properties, PropertiesGenerateCommand.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `add_library`, `set`, `get_property`, `if`, `message`, `endif`.
- Important state variables: `CMAKE_EXPORT_COMPILE_COMMANDS`.
- Embedded file/fixture references: `empty.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `empty.c`.
- Depends on suite-level command patterns such as `if`, `endif`, `set`, `add_library`, `message`, `string`.

## Integration Points
- Lives under the `ExportCompileCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (empty.c) show which generated or source artifacts the test expects to exist.
