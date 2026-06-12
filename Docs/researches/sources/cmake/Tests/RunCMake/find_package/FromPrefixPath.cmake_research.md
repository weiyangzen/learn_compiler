# Research: sources/cmake/Tests/RunCMake/find_package/FromPrefixPath.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `foreach`, `unset`, `find_package`, `message`, `endforeach`; package calls `find_package(Resolved)`; variables `ENV_PATH`, `PATH`, `CMAKE_PREFIX_PATH`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_FIND_USE_CMAKE_PATH`, `NO_CMAKE_PATH`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Resolved`; iterates over a variable list to replay the same lookup under multiple root/path settings.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `foreach`, `unset`, `find_package`, `message`, `endforeach`; nearby fixture files `FromPrefixPath-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `FromPrefixPath` scenario; the closest same-family or same-directory fixtures are `FromPrefixPath-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `Resolved`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `FromPrefixPath` directly in the `find_package` suite. Human-readable status output is also used as a behavioral signal.
