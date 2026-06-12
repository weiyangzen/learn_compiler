# Research: sources/cmake/Tests/RunCMake/find_package/NestedConfig.cmake

## Purpose
Config-mode package entry point used by the local `find_package` tests. It exposes or mutates package variables, may delegate to nested packages, and provides the observable behavior the driver script asserts.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `set`, `find_package`; package calls `find_package(Outer)`; variables `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Outer`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `set`, `find_package`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `NestedConfig` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `Outer`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `NestedConfig` directly in the `find_package` suite.
