# Research: sources/cmake/Tests/RunCMake/find_package/MissingNormalWarnNoModuleNew.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`; package calls `find_package(NotHere)`; variables `CMAKE_FIND_PACKAGE_WARN_NO_MODULE`, `CMAKE_MINIMUM_REQUIRED_VERSION`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `NotHere`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`; nearby fixture files `MissingNormalWarnNoModuleNew-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingNormalWarnNoModuleNew` scenario; the closest same-family or same-directory fixtures are `MissingNormalWarnNoModuleNew-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `NotHere`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingNormalWarnNoModuleNew` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
