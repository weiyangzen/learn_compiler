# Research: sources/cmake/Tests/RunCMake/ExportWithoutLanguage/NoLanguage.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake regression covering export logic in projects that do not enable a build language. Representative cases: NoLanguage.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `export`.
- Embedded file/fixture references: `header.h`, `/export.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `header.h`, `/export.cmake`.
- Depends on suite-level command patterns such as `include`, `cmake_minimum_required`, `project`, `add_library`, `export`, `run_cmake`.

## Integration Points
- Lives under the `ExportWithoutLanguage` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (header.h, /export.cmake) show which generated or source artifacts the test expects to exist.
