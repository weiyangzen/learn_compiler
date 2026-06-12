# Research: sources/cmake/Tests/RunCMake/find_package/PackageRootNestedModule.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `list`, `set`, `function`, `string`, `message`, `endfunction`, `macro`; package calls `find_package(Foo)`; variables `CMAKE_MODULE_PATH`, `CMAKE_CURRENT_SOURCE_DIR`, `FOO_TEST_PATH_FOO`, `FOO_TEST_PATH_ZOT`, `BAR_TEST_PATH_FOO`, `BAR_TEST_PATH_BAR`, `BAR_TEST_PATH_ZOT`.

## Control Flow
The script runs in straightforward CMake order and defines helpers `PrintPath`, `CleanUpPackageRootTest`, `RunPackageRootTest`; issues package lookups in this order: `Foo`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `list`, `set`, `function`, `string`, `message`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `PackageRootNestedModule-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `PackageRootNestedModule` scenario; the closest same-family or same-directory fixtures are `PackageRootNestedModule-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `Foo`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `PackageRootNestedModule` directly in the `find_package` suite.
