# Research: sources/cmake/Tests/RunCMake/find_package/FromPATHEnv.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `find_package`, `foreach`, `unset`, `message`, `endforeach`; package calls `find_package(Resolved)`; variables `ENV_PATH`, `PATH`, `ENV_CMAKE_PREFIX_PATH`, `CMAKE_PREFIX_PATH`, `CMAKE_FIND_DEBUG_MODE`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_FIND_USE_SYSTEM_ENVIRONMENT_PATH`, `NO_SYSTEM_ENVIRONMENT_PATH`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Resolved`; iterates over a variable list to replay the same lookup under multiple root/path settings.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `find_package`, `foreach`, `unset`, `message`, `endforeach`; nearby fixture files `FromPATHEnv-stderr.txt`, `FromPATHEnv-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `FromPATHEnv` scenario; the closest same-family or same-directory fixtures are `FromPATHEnv-stderr.txt`, `FromPATHEnv-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`; its lookup surface touches packages `Resolved`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `FromPATHEnv` directly in the `find_package` suite. The scenario emits debug-find traces, so noise or reordered probes are test-significant. Human-readable status output is also used as a behavioral signal.
