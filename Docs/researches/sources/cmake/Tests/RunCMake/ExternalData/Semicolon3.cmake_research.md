# Research: sources/cmake/Tests/RunCMake/ExternalData/Semicolon3.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `ExternalData_Expand_Arguments`, `if`, `message`, `else`, `endif`.
- Important state variables: `ExternalData_URL_TEMPLATES`, `input`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `ExternalData`.
- Depends on suite-level command patterns such as `set`, `include`, `message`, `run_cmake`, `ExternalData_Expand_Arguments`, `if`.

## Integration Points
- Lives under the `ExternalData` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
