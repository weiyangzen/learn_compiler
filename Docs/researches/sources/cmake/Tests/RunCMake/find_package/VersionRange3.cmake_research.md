# Research: sources/cmake/Tests/RunCMake/find_package/VersionRange3.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`, `if`, `message`, `endif`; package calls `find_package(VersionRange)`; variables `CMAKE_MODULE_PATH`, `CMAKE_CURRENT_SOURCE_DIR`, `VERSION_EQUAL`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `VersionRange`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`, `if`, `message`, `endif`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `VersionRange3` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `VersionRange`.

## Risks
## Risks
version-range parsing is vulnerable to off-by-one endpoint handling and normalization differences such as leading zeros or inclusive/exclusive bounds.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `VersionRange3` directly in the `find_package` suite.
