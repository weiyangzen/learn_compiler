# Research: sources/cmake/Tests/RunCMake/find_package/SearchPaths.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `find_package`; package calls `find_package(SearchPaths)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `SearchPaths`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `find_package`; the `SearchPaths_ROOT` prefix supplied by the harness and CMake's built-in config-search layout rules; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`; its lookup surface touches packages `SearchPaths`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset. Failure propagation is intentional and part of the expected outcome.
