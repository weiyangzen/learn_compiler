# Research: sources/cmake/Tests/RunCMake/CpsExportImportInstall/TestLibrary.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake scenario exercising install-tree export(PACKAGE_INFO) and consumer import resolution. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Key CMake commands: `project`, `set`, `add_library`, `target_sources`, `target_link_libraries`, `install`.
- Important state variables: `CMAKE_INSTALL_PREFIX`.
- Embedded file/fixture references: `liba/liba.c`, `liba/liba.h`, `libb/libb.c`, `libb/libb.h`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `liba/liba.c`, `liba/liba.h`, `libb/libb.c`, `libb/libb.h`.
- Depends on suite-level command patterns such as `set`, `install`, `project`, `include`, `run_cmake_command`, `build_project`.

## Integration Points
- Lives under the `CpsExportImportInstall` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (liba/liba.c, liba/liba.h, libb/libb.c, libb/libb.h) show which generated or source artifacts the test expects to exist.
