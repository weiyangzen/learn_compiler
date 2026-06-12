# Research: sources/cmake/Tests/RunCMake/find_package/FindRootPathAndPrefixPathWithCommonSubdir.cmake

## Purpose
Find-module helper for a module-mode `find_package` scenario. It models how a package module communicates found artifacts and package metadata back to the caller.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `message`, `find_package`, `if`, `endif`, `unset`; package calls `find_package(Foo)`; variables `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_FIND_ROOT_PATH_MODE_PACKAGE`, `CMAKE_FIND_ROOT_PATH`, `CMAKE_PREFIX_PATH`, `NO_CMAKE_ENVIRONMENT_PATH`, `NO_SYSTEM_ENVIRONMENT_PATH`, `CMAKE_SYSTEM_PREFIX_PATH`, `NO_CMAKE_SYSTEM_PATH`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Foo`.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `message`, `find_package`, `if`, `endif`, `unset`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `FindRootPathAndPrefixPathWithCommonSubdir` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `Foo`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `FindRootPathAndPrefixPathWithCommonSubdir` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome. Human-readable status output is also used as a behavioral signal.
