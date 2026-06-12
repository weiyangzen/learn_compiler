# Research: sources/cmake/Tests/RunCMake/find_package/UnwindInclude/UnwindInvalidFindPackage.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`; package calls `find_package(foo)`, `find_package(bar)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `foo` -> `bar`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`; the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `NoOp.cmake`, `NoUnwind.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `NoOp.cmake`, `NoUnwind.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`; its lookup surface touches packages `foo`, `bar`.

## Risks
## Risks
unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
It is loaded transitively by one of the `UnwindInclude*` drivers to validate `UNWIND_INCLUDE` semantics.
