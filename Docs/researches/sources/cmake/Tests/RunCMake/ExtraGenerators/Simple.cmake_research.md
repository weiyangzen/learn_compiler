# Research: sources/cmake/Tests/RunCMake/ExtraGenerators/Simple.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite checking availability/error handling for extra generators. Representative cases: Simple.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `add_subdirectory`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Depends on suite-level command patterns such as `set`, `include`, `enable_language`, `cmake_minimum_required`, `project`, `foreach`.

## Integration Points
- Lives under the `ExtraGenerators` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
