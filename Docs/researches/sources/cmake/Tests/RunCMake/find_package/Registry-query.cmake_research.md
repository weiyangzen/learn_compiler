# Research: sources/cmake/Tests/RunCMake/find_package/Registry-query.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `macro`, `unset`, `endmacro`, `cmake_policy`, `set`, `find_package`, `clean`, `if`; package calls `find_package(RegistryView)`, `find_package(RegistryView32)`, `find_package(RegistryView64)`; variables `FILE_DIR`, `FILE_DIR2`, `PATHS`, `CMAKE_CURRENT_SOURCE_DIR`, `NO_DEFAULT_PATH`, `REGISTRY_VIEW`, `CURRENT_SOURCE_DIR`.

## Control Flow
The script runs in straightforward CMake order and defines helpers `CLEAN`; issues package lookups in this order: `RegistryView` -> `RegistryView32` -> `RegistryView64`.

## Dependencies
Key dependencies are built-in CMake commands such as `macro`, `unset`, `endmacro`, `cmake_policy`, `set`, `find_package`; Windows registry-view semantics when the host platform enables those tests; nearby fixture files `Registry-query-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `Registry-query` scenario; the closest same-family or same-directory fixtures are `Registry-query-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `RegistryView`, `RegistryView32`, `RegistryView64`.

## Risks
## Risks
Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `Registry-query` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
