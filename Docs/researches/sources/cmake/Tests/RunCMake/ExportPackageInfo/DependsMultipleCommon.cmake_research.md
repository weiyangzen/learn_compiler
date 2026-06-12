# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/DependsMultipleCommon.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `target_link_libraries`, `install`, `export`.
- Embedded file/fixture references: `foo.cxx`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `foo.cxx`.
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependsMultiple.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependsMultipleDifferentNamespace.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependsMultipleDifferentSets.cmake`.
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (foo.cxx) show which generated or source artifacts the test expects to exist.
