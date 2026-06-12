# Research: sources/cmake/Tests/RunCMake/CpsExportImportBuild/TestExecutable.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake scenario exercising export(PACKAGE_INFO) and CPS-style build-tree export/import wiring. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Key CMake commands: `project`, `set`, `find_package`, `add_executable`, `target_link_libraries`, `install`.
- Important state variables: `liba_DIR`, `libb_DIR`.
- Embedded file/fixture references: `app.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `app.c`.
- Depends on suite-level command patterns such as `set`, `project`, `install`, `include`, `build_project`, `target_link_libraries`.

## Integration Points
- Lives under the `CpsExportImportBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (app.c) show which generated or source artifacts the test expects to exist.
