# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddCustomCommand.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `add_executable`, `get_property`, `set_property`, `add_dependencies`, `add_custom_command`, `add_custom_target`.
- Important state variables: `CMAKE_CROSSCOMPILING`.
- Embedded file/fixture references: `simple_src_exiterror.c`, `emulator_unexpected.c`, `../pseudo_emulator.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `simple_src_exiterror.c`, `emulator_unexpected.c`, `../pseudo_emulator.c`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `add_executable`, `return`, `add_test`.

## Integration Points
- Lives under the `CrosscompilingEmulator` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (simple_src_exiterror.c, emulator_unexpected.c, ../pseudo_emulator.c) show which generated or source artifacts the test expects to exist.
