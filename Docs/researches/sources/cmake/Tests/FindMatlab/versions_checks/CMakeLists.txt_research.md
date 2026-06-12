# Research: sources/cmake/Tests/FindMatlab/versions_checks/CMakeLists.txt

## Purpose
This file locates Matlab and wires the result into the test build.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, enable_testing, project, set, if, message, endif, find_package, matlab_get_release_name_from_version, matlab_get_version_from_release_name.
- Key CMake variables: MCR_ROOT, release_name, version.

## Control Flow
- Starts by declaring the `versions_checks` project context.
- Runs `find_package` for Matlab before consumers are declared.

## Dependencies
- External package discovery depends on: Matlab.

## Integration Points
- The file integrates with the broader CMake test suite by being included or configured from the surrounding test directory.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.
- Optional discovery paths may allow partial configuration success that hides missing features until later commands run.

## Test/Build Signals
- Configured under project declaration `versions_checks`.
- Positive configuration requires `find_package` to resolve Matlab.
