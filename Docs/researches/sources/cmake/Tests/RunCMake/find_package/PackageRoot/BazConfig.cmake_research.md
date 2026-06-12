# Research: sources/cmake/Tests/RunCMake/find_package/PackageRoot/BazConfig.cmake

## Purpose
Config-mode package entry point used by the local `find_package` tests. It exposes or mutates package variables, may delegate to nested packages, and provides the observable behavior the driver script asserts.

## Important APIs/Data Structures
Important APIs and data carriers are commands `include`, `find_dependency`; variables `PATHS`, `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
The script runs in straightforward CMake order and delegates with `include()` to `CMakeFindDependencyMacro`.

## Dependencies
Key dependencies are built-in CMake commands such as `include`, `find_dependency`; the sibling `PackageRoot` module/config fixtures and the `CMP0074` package-root policy; nearby fixture files `BarConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`, `FindFoo.cmake`, `FindGlobalTarget.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `BarConfig.cmake`, `BizConfig.cmake`, `FindBar.cmake`, `FindFoo.cmake`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
It is loaded transitively from one of the `PackageRoot*` drivers through `find_package`, `find_file`, `find_path`, or `find_program`.
