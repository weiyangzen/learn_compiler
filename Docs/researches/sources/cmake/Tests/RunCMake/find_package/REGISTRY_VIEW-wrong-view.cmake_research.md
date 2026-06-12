# Research: sources/cmake/Tests/RunCMake/find_package/REGISTRY_VIEW-wrong-view.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`; package calls `find_package(result)`; variables `REGISTRY_VIEW`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `result`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`; Windows registry-view semantics when the host platform enables those tests; nearby fixture files `REGISTRY_VIEW-wrong-view-result.txt`, `REGISTRY_VIEW-wrong-view-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `REGISTRY_VIEW-wrong-view` scenario; the closest same-family or same-directory fixtures are `REGISTRY_VIEW-wrong-view-result.txt`, `REGISTRY_VIEW-wrong-view-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`; its lookup surface touches packages `result`.

## Risks
## Risks
Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `REGISTRY_VIEW-wrong-view` directly in the `find_package` suite.
