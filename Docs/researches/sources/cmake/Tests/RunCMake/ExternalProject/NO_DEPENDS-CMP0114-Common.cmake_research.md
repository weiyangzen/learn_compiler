# Research: sources/cmake/Tests/RunCMake/ExternalProject/NO_DEPENDS-CMP0114-Common.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set_property`, `ExternalProject_Add`, `ExternalProject_Add_Step`, `ExternalProject_Add_StepTargets`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `ExternalProject RESULT_VARIABLE GOO`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExternalProject/NO_DEPENDS-CMP0114-NEW.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/NO_DEPENDS-CMP0114-OLD.cmake`, `sources/cmake/Tests/RunCMake/ExternalProject/NO_DEPENDS-CMP0114-WARN.cmake`.
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
