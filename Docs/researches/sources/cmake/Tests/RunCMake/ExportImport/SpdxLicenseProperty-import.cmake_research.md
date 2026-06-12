# Research: sources/cmake/Tests/RunCMake/ExportImport/SpdxLicenseProperty-import.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite checking target export/import fidelity for interfaces, dependencies, and metadata properties. Representative cases: ${case}-export, ${case}-export-build, ${case}-export-install, ${case}-import, ${case}-import-build.

## Important APIs/Data Structures
- Key CMake commands: `find_package`, `get_property`, `if`, `message`, `endif`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Depends on suite-level command patterns such as `install`, `set`, `add_library`, `target_link_libraries`, `find_package`, `unset`.

## Integration Points
- Lives under the `ExportImport` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
