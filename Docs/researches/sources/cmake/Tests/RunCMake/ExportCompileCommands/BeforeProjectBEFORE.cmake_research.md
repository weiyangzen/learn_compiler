# Research: sources/cmake/Tests/RunCMake/ExportCompileCommands/BeforeProjectBEFORE.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for compile_commands.json generation, custom rules, and target property coverage. Representative cases: BeforeProject, CustomCompileRule, Properties, PropertiesGenerateCommand.

## Important APIs/Data Structures
- Key CMake commands: `set`.
- Important state variables: `CMAKE_EXPORT_COMPILE_COMMANDS`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Depends on suite-level command patterns such as `if`, `endif`, `set`, `add_library`, `message`, `string`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExportCompileCommands/RunCMakeTest.cmake`.
- Lives under the `ExportCompileCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
