# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/config/bar-config-version.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `else`, `endif`, `elseif`.
- Important state variables: `PACKAGE_VERSION`, `PACKAGE_VERSION_COMPATIBLE`, `PACKAGE_VERSION_EXACT`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
