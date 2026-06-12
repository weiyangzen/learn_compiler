# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/Config.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Key CMake commands: `project`, `get_property`, `if`, `set`, `else`, `endif`, `add_library`, `install`, `export`.
- Important state variables: `CMAKE_CONFIGURATION_TYPES`, `CMAKE_BUILD_TYPE`.
- Embedded file/fixture references: `foo.cxx`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `foo.cxx`.
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/ExportPackageInfo/EmptyConfig.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (foo.cxx) show which generated or source artifacts the test expects to exist.
