# Research: sources/cmake/Tests/RunCMake/DisallowedCommands/CMP0033-NEW.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake policy suite checking that commands forbidden by newer policies fail with the expected diagnostics. Representative cases: ${p}-NEW.

## Important APIs/Data Structures
- Key CMake commands: `export_library_dependencies`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Depends on suite-level command patterns such as `include`, `subdir_depends`, `use_mangled_mesa`, `load_command`, `output_required_files`, `export_library_dependencies`.

## Integration Points
- Lives under the `DisallowedCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
