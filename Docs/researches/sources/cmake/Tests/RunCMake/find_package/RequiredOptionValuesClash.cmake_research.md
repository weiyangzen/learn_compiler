# Research: sources/cmake/Tests/RunCMake/find_package/RequiredOptionValuesClash.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`, `message`; package calls `find_package(Foo)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Foo`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`, `message`; nearby fixture files `RequiredOptionValuesClash-result.txt`, `RequiredOptionValuesClash-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `RequiredOptionValuesClash` scenario; the closest same-family or same-directory fixtures are `RequiredOptionValuesClash-result.txt`, `RequiredOptionValuesClash-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`; its lookup surface touches packages `Foo`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `RequiredOptionValuesClash` directly in the `find_package` suite.
