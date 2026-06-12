# Research: sources/cmake/Tests/RunCMake/find_package/IgnoreInstallPrefix.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`, `if`, `message`, `endif`, `set`; package calls `find_package(Bar)`; variables `CMAKE_FIND_USE_INSTALL_PREFIX`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Bar`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`, `if`, `message`, `endif`, `set`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `IgnoreInstallPrefix` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `Bar`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `IgnoreInstallPrefix` directly in the `find_package` suite.
