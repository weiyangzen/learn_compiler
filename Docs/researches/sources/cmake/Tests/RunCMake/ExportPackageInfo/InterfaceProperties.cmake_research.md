# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/InterfaceProperties.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `target_compile_features`, `target_compile_options`, `target_compile_definitions`, `target_include_directories`, `target_link_directories`, `target_link_options`, `target_link_libraries`, `set_property`, `install`.
- Embedded file/fixture references: `/usr/lib/libm.s`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `/usr/lib/libm.s`.
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (/usr/lib/libm.s) show which generated or source artifacts the test expects to exist.
