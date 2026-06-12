# Research: sources/cmake/Tests/RunCMake/find_package/EmptyRoots.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `foreach`, `endforeach`, `block`, `find_package`, `endblock`; package calls `find_package(dummy)`; variables `CMAKE_FIND_ROOT_PATH`, `NO_DEFAULT_PATH`, `PATHS`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `dummy`; iterates over a variable list to replay the same lookup under multiple root/path settings; uses `block()` scoping so temporary variables do not leak across iterations.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `foreach`, `endforeach`, `block`, `find_package`, `endblock`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `EmptyRoots` scenario; the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `dummy`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `EmptyRoots` directly in the `find_package` suite.
