# Research: sources/cmake/Tests/RunCMake/find_package/SetFoundResolved.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `execute_process`, `set`, `find_package`, `message`, `file`; package calls `find_package(Resolved)`; variables `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_PREFIX_PATH`, `CMAKE_FIND_PACKAGE_RESOLVE_SYMLINKS`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Resolved`; spawns subprocesses to create symlinks, import registry keys, or query host tools.

## Dependencies
Key dependencies are built-in CMake commands such as `execute_process`, `set`, `find_package`, `message`, `file`; nearby fixture files `SetFoundResolved-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `SetFoundResolved` scenario; the closest same-family or same-directory fixtures are `SetFoundResolved-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `Resolved`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `SetFoundResolved` directly in the `find_package` suite.
