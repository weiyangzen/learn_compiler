# Research: sources/cmake/Tests/RunCMake/find_package/REGISTRY_VIEW-propagated.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`; package calls `find_package(RegistryView)`; variables `CMAKE_MODULE_PATH`, `CMAKE_CURRENT_SOURCE_DIR`, `REGISTRY_VIEW`, `EXPECTED_REGISTRY_VIEW`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `RegistryView`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`; Windows registry-view semantics when the host platform enables those tests; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `REGISTRY_VIEW-propagated` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `RegistryView`.

## Risks
## Risks
Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `REGISTRY_VIEW-propagated` directly in the `find_package` suite.
