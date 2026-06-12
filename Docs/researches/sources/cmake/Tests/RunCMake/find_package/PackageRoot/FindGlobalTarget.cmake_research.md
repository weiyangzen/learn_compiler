# Research: sources/cmake/Tests/RunCMake/find_package/PackageRoot/FindGlobalTarget.cmake

## Purpose
Find-module helper for a module-mode `find_package` scenario. It models how a package module communicates found artifacts and package metadata back to the caller.

## Important APIs/Data Structures
Important APIs and data carriers are commands `add_library`, `add_executable`, `find_package`; package calls `find_package(SimpleTarget)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `SimpleTarget`.

## Dependencies
Key dependencies are built-in CMake commands such as `add_library`, `add_executable`, `find_package`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`, `FindFoo.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`; its lookup surface touches packages `SimpleTarget`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
It is loaded transitively from one of the `PackageRoot*` drivers through `find_package`, `find_file`, `find_path`, or `find_program`.
