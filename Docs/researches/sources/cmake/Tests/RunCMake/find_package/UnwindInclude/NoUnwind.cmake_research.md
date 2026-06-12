# Research: sources/cmake/Tests/RunCMake/find_package/UnwindInclude/NoUnwind.cmake

## Purpose
Scenario or helper script for the `find_package` RunCMake subset. It sets up one focused edge case around package discovery, version handling, policy scoping, registry lookup, root-path logic, or configure-log reporting.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`, `include`; package calls `find_package(SecondarySuccessful)`; variables `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `SecondarySuccessful`; delegates with `include()` to `${CMAKE_CURRENT_LIST_DIR}/NoOp.cmake`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`, `include`; the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `NoOp.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`, `UnwindBlock.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `NoOp.cmake`, `PrimaryUnwindConfig.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`; its lookup surface touches packages `SecondarySuccessful`.

## Risks
## Risks
unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
It is loaded transitively by one of the `UnwindInclude*` drivers to validate `UNWIND_INCLUDE` semantics.
