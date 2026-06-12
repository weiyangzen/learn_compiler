# Research: sources/cmake/Tests/RunCMake/ExternalData/SubDirectory1/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Key CMake commands: `set`, `ExternalData_Expand_Arguments`, `if`, `message`, `else`, `endif`.
- Important state variables: `input`, `output`.
- Embedded file/fixture references: `../Data.txt`, `/Data.txt`, `/../Data.txt`, `Data.txt`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `../Data.txt`, `/Data.txt`, `/../Data.txt`, `Data.txt`.
- Depends on suite-level command patterns such as `set`, `include`, `message`, `run_cmake`, `ExternalData_Expand_Arguments`, `if`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExternalData/RunCMakeTest.cmake`.
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExternalData/CMakeLists.txt`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExternalData` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
- Local fixture references (../Data.txt, /Data.txt, /../Data.txt, Data.txt) show which generated or source artifacts the test expects to exist.
