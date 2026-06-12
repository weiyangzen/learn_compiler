# Research: sources/cmake/Tests/RunCMake/CpsExportImportBuild/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake scenario exercising export(PACKAGE_INFO) and CPS-style build-tree export/import wiring. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `include`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${RunCMake_TEST}.cmake`.
- Depends on suite-level command patterns such as `set`, `project`, `install`, `include`, `build_project`, `target_link_libraries`.

## Integration Points
- Lives under the `CpsExportImportBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
