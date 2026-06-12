# Research: sources/cmake/Tests/RunCMake/ExternalProject/DetectJobServer.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Key CMake commands: `include`, `ExternalProject_Add`, `ExternalProject_Add_Step`.
- Embedded file/fixture references: `ep.txt`, `ep_second_step.txt`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `ExternalProject`.
- Touches sibling fixtures or expected-output files: `ep.txt`, `ep_second_step.txt`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (ep.txt, ep_second_step.txt) show which generated or source artifacts the test expects to exist.
