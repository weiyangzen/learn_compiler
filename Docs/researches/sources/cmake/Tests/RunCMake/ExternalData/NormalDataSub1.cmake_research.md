# Research: sources/cmake/Tests/RunCMake/ExternalData/NormalDataSub1.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `ExternalData_Expand_Arguments`, `if`, `message`, `else`, `endif`.
- Important state variables: `ExternalData_URL_TEMPLATES`, `input`, `output`.
- Embedded file/fixture references: `SubDirectory1/Data.txt`, `/SubDirectory1/Data.txt`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `ExternalData`.
- Touches sibling fixtures or expected-output files: `SubDirectory1/Data.txt`, `/SubDirectory1/Data.txt`.
- Depends on suite-level command patterns such as `set`, `include`, `message`, `run_cmake`, `ExternalData_Expand_Arguments`, `if`.

## Integration Points
- Lives under the `ExternalData` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (SubDirectory1/Data.txt, /SubDirectory1/Data.txt) show which generated or source artifacts the test expects to exist.
