# Research: sources/cmake/Tests/RunCMake/find_package/MixedModeOptions.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`; package calls `find_package(NotHere)`; variables `NO_DEFAULT_PATH`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `NotHere`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`; nearby fixture files `MixedModeOptions-result.txt`, `MixedModeOptions-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MixedModeOptions` scenario; the closest same-family or same-directory fixtures are `MixedModeOptions-result.txt`, `MixedModeOptions-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`; its lookup surface touches packages `NotHere`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MixedModeOptions` directly in the `find_package` suite.
