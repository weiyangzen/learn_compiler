# Research: sources/cmake/Tests/RunCMake/find_package/SearchPaths_prefix_pkg_share_cmake_pkg-stderr.txt

## Purpose
Expected stderr oracle for `SearchPaths_prefix_pkg_share_cmake_pkg`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `  find_package considered the following locations for SearchPaths's Co`; `  module:`; `    .*/Tests/RunCMake/find_package/SearchPaths_prefix_pkg_share_cmake_`; `    .*/Tests/RunCMake/find_package/SearchPaths_prefix_pkg_share_cmake_`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the `SearchPaths_ROOT` prefix supplied by the harness and CMake's built-in config-search layout rules; nearby fixture files `SearchPaths_prefix_pkg_share_cmake_pkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `SearchPaths_prefix_pkg_share_cmake_pkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
This file is an expected oracle for the `SearchPaths_prefix_pkg_share_cmake_pkg` scenario and is matched by the RunCMake harness.
