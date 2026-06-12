# Research: sources/cmake/Tests/RunCMake/find_package/SearchPaths_prefix_pkg_share_cmake_pkg.cmake

## Purpose
Thin wrapper around `SearchPaths.cmake` for one install-layout permutation. The wrapper relies on `SearchPaths_ROOT` supplied by the harness so the common script tests one concrete directory pattern at a time.

## Important APIs/Data Structures
Important APIs and data carriers are commands `include`; variables `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
The script runs in straightforward CMake order and delegates with `include()` to `"${CMAKE_CURRENT_SOURCE_DIR}/SearchPaths.cmake"`.

## Dependencies
Key dependencies are built-in CMake commands such as `include`; the `SearchPaths_ROOT` prefix supplied by the harness and CMake's built-in config-search layout rules; nearby fixture files `SearchPaths_prefix_pkg_share_cmake_pkg-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `SearchPaths_prefix_pkg_share_cmake_pkg-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset.
