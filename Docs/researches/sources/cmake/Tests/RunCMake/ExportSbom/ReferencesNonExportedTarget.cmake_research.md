# Research: sources/cmake/Tests/RunCMake/ExportSbom/ReferencesNonExportedTarget.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for explicit SBOM export/install generation and validation. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Key CMake commands: `include`, `export`.
- Embedded file/fixture references: `/../Sbom/ReferencesNonExportedTarget.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${CMAKE_CURRENT_LIST_DIR}/../Sbom/ReferencesNonExportedTarget.cmake`.
- Touches sibling fixtures or expected-output files: `/../Sbom/ReferencesNonExportedTarget.cmake`.
- Depends on suite-level command patterns such as `include`, `file`, `export`, `set`, `run_cmake_install`, `list`.

## Integration Points
- Lives under the `ExportSbom` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (/../Sbom/ReferencesNonExportedTarget.cmake) show which generated or source artifacts the test expects to exist.
