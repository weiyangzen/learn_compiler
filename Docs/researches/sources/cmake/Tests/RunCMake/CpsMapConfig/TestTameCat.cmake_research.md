# Research: sources/cmake/Tests/RunCMake/CpsMapConfig/TestTameCat.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake scenario validating imported configuration mapping across multiple configuration axes. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Key CMake commands: `project`, `set`, `include`, `target_compile_definitions`.
- Important state variables: `ANIMAL_CONFIGS`.
- Embedded file/fixture references: `TestMappedConfig.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `TestMappedConfig.cmake`.
- Touches sibling fixtures or expected-output files: `TestMappedConfig.cmake`.
- Depends on suite-level command patterns such as `set`, `include`, `project`, `build_project`, `target_compile_definitions`, `if`.

## Integration Points
- Lives under the `CpsMapConfig` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (TestMappedConfig.cmake) show which generated or source artifacts the test expects to exist.
