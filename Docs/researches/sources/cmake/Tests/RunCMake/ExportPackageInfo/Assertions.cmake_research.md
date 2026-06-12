# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/Assertions.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Helper entry points: `expect_value`, `expect_array`, `expect_object`, `expect_null`, `expect_missing`, `_expect`.
- Key CMake commands: `macro`, `if`, `list`, `set`, `return`, `endif`, `endmacro`, `function`, `string`, `_expect`.
- Important state variables: `RunCMake_TEST_FAILED`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `expect_value`, `export`, `add_library`, `install`, `set`, `run_cmake`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExportPackageInfo/Appendix-check.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/CompileOnly-check.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/Config-check.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependencyVersionCMake-check.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependencyVersionCps-check.cmake`.
- Lives under the `ExportPackageInfo` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
