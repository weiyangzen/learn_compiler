# Research: sources/cmake/Tests/RunCMake/find_package/UnwindIncludeSecondary.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `set`, `find_package`; package calls `find_package(PrimaryUnwind)`; variables `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `PrimaryUnwind`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `set`, `find_package`; the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `UnwindIncludeSecondary-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `UnwindIncludeSecondary` scenario; the closest same-family or same-directory fixtures are `UnwindIncludeSecondary-stderr.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `PrimaryUnwind`.

## Risks
## Risks
unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `UnwindIncludeSecondary` directly in the `find_package` suite.
