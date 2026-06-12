# Research: sources/cmake/Tests/RunCMake/CpsExportImportBuild/TestLibrary.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake scenario exercising export(PACKAGE_INFO) and CPS-style build-tree export/import wiring. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Key CMake commands: `project`, `add_library`, `target_sources`, `target_link_libraries`, `install`, `export`.
- Embedded file/fixture references: `liba/liba.c`, `liba/liba.h`, `libb/libb.c`, `libb/libb.h`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `liba/liba.c`, `liba/liba.h`, `libb/libb.c`, `libb/libb.h`.
- Depends on suite-level command patterns such as `set`, `project`, `install`, `include`, `build_project`, `target_link_libraries`.

## Integration Points
- Lives under the `CpsExportImportBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (liba/liba.c, liba/liba.h, libb/libb.c, libb/libb.h) show which generated or source artifacts the test expects to exist.
