# Research: sources/cmake/Tests/RunCMake/find_package/RequiredVarNested.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`; package calls `find_package(RequiredVarNested)`; variables `CMAKE_FIND_REQUIRED`, `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `RequiredVarNested`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`; nearby fixture files `RequiredVarNested-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `RequiredVarNested` scenario; the closest same-family or same-directory fixtures are `RequiredVarNested-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `RequiredVarNested`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `RequiredVarNested` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
