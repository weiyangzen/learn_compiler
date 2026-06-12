# Research: sources/cmake/Tests/RunCMake/find_package/IgnorePrefixPath.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`, `if`, `message`, `endif`; package calls `find_package(Bar)`, `find_package(Bar2)`; variables `CMAKE_PREFIX_PATH`, `CMAKE_SOURCE_DIR`, `CMAKE_IGNORE_PREFIX_PATH`, `CMAKE_SYSTEM_IGNORE_PREFIX_PATH`, `CMAKE_FIND_ROOT_PATH`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Bar` -> `Bar2`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`, `if`, `message`, `endif`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `IgnorePrefixPath` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `Bar`, `Bar2`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `IgnorePrefixPath` directly in the `find_package` suite.
