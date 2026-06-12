# Research: sources/cmake/Tests/RunCMake/find_package/PackageRoot/FindFoo.cmake

## Purpose
Find-module helper for a module-mode `find_package` scenario. It models how a package module communicates found artifacts and package metadata back to the caller.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_file`, `find_path`, `find_program`, `if`, `find_package`, `elseif`, `endif`; package calls `find_package(Bar)`; variables `PATH_SUFFIXES`, `FOO_TEST_PATH_FOO`, `FOO_TEST_PATH_ZOT`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Bar`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_file`, `find_path`, `find_program`, `if`, `find_package`, `elseif`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `FindFoo.cmake`, `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `FindFoo.cmake`, `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`; its lookup surface touches packages `Bar`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
It is loaded transitively from one of the `PackageRoot*` drivers through `find_package`, `find_file`, `find_path`, or `find_program`.
