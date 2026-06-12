# Research: sources/cmake/Tests/RunCMake/find_package/PackageRootRelative.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `set`, `file`, `find_package`, `message`; package calls `find_package(Relative)`; variables `CMAKE_CURRENT_BINARY_DIR`, `PACKAGE_VERSION`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Relative`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `set`, `file`, `find_package`, `message`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `PackageRootRelative-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `PackageRootRelative` scenario; the closest same-family or same-directory fixtures are `PackageRootRelative-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `Relative`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `PackageRootRelative` directly in the `find_package` suite. Human-readable status output is also used as a behavioral signal.
