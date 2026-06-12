# Research: sources/cmake/Tests/RunCMake/ExcludeFromAll/single-config.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite checking EXCLUDE_FROM_ALL semantics and generator constraints. Representative cases: ${case}, ${case}-build, error-on-mixed-config.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `add_executable`, `set_property`, `file`, `set`.
- Important state variables: `TARGET_FILE_tool_$<CONFIG>`.
- Embedded file/fixture references: `main.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `main.c`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `message`, `run_single_config_test`, `include`.

## Integration Points
- Lives under the `ExcludeFromAll` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (main.c) show which generated or source artifacts the test expects to exist.
