# Research: sources/cmake/Tests/RunCMake/find_package/GlobalImportTarget.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `function`, `get_target_property`, `message`, `endfunction`, `list`, `find_package`, `assess_target_property`, `set`; package calls `find_package(GlobalTarget)`, `find_package(GlobalVarTarget)`, `find_package(LocalTarget)`, `find_package(GlobalTargetNoVar)`, `find_package(Baz)`, `find_package(Biz)`; variables `CMAKE_MODULE_PATH`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_FIND_PACKAGE_TARGETS_GLOBAL`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `GlobalTarget` -> `GlobalVarTarget` -> `LocalTarget` -> `GlobalTargetNoVar` -> `Baz` -> `Biz` -> `Simple`.

## Dependencies
Key dependencies are built-in CMake commands such as `function`, `get_target_property`, `message`, `endfunction`, `list`, `find_package`; nearby fixture files `GlobalImportTarget-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `GlobalImportTarget` scenario; the closest same-family or same-directory fixtures are `GlobalImportTarget-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `GlobalTarget`, `GlobalVarTarget`, `LocalTarget`, `GlobalTargetNoVar`, `Baz`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `GlobalImportTarget` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome. Human-readable status output is also used as a behavioral signal.
