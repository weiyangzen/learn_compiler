# Research: sources/cmake/Tests/RunCMake/ExportImport/BuildInstallInterfaceGenex-export.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite checking target export/import fidelity for interfaces, dependencies, and metadata properties. Representative cases: ${case}-export, ${case}-export-build, ${case}-export-install, ${case}-import, ${case}-import-build.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `add_library`, `target_compile_definitions`, `target_link_libraries`, `install`, `export`.
- Embedded file/fixture references: `foo.c`, `locallib.c`, `install-config.cmake`, `build-config.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `foo.c`, `locallib.c`, `install-config.cmake`, `build-config.cmake`.
- Depends on suite-level command patterns such as `install`, `set`, `add_library`, `target_link_libraries`, `find_package`, `unset`.

## Integration Points
- Lives under the `ExportImport` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (foo.c, locallib.c, install-config.cmake, build-config.cmake) show which generated or source artifacts the test expects to exist.
