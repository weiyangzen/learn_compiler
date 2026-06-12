# Research: sources/cmake/Tests/RunCMake/find_package/PackageRoot/LocalPackConfig.cmake

## Purpose
Config-mode package entry point used by the local `find_package` tests. It exposes or mutates package variables, may delegate to nested packages, and provides the observable behavior the driver script asserts.

## Important APIs/Data Structures
Important APIs and data carriers are commands `add_library`, `add_executable`.

## Control Flow
The script runs in straightforward CMake order and executes top-to-bottom as a small scenario script without additional abstraction layers.

## Dependencies
Key dependencies are built-in CMake commands such as `add_library`, `add_executable`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`, `FindFoo.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `BarConfig.cmake`, `BazConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
It is loaded transitively from one of the `PackageRoot*` drivers through `find_package`, `find_file`, `find_path`, or `find_program`.
