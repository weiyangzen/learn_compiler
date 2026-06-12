# Research: sources/cmake/Tests/RunCMake/find_package/UnwindInclude/UnwindFunction.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `cmake_policy`, `function`, `find_package`, `endfunction`, `set`, `return`, `f`, `g`; package calls `find_package(foo)`.

## Control Flow
The script runs in straightforward CMake order and defines helpers `f`, `g`; issues package lookups in this order: `foo`.

## Dependencies
Key dependencies are built-in CMake commands such as `cmake_policy`, `function`, `find_package`, `endfunction`, `set`, `return`; the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `NoOp.cmake`, `NoUnwind.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `NoOp.cmake`, `NoUnwind.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`; its lookup surface touches packages `foo`.

## Risks
## Risks
unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
It is loaded transitively by one of the `UnwindInclude*` drivers to validate `UNWIND_INCLUDE` semantics.
