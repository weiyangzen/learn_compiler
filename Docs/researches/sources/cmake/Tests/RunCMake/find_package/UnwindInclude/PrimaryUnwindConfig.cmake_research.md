# Research: sources/cmake/Tests/RunCMake/find_package/UnwindInclude/PrimaryUnwindConfig.cmake

## Purpose
Config-mode package entry point used by the local `find_package` tests. It exposes or mutates package variables, may delegate to nested packages, and provides the observable behavior the driver script asserts.

## Important APIs/Data Structures
Important APIs and data carriers are commands `include`, `set`; variables `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
The script runs in straightforward CMake order and delegates with `include()` to `${CMAKE_CURRENT_LIST_DIR}/${UNWIND_TARGET}.cmake`.

## Dependencies
Key dependencies are built-in CMake commands such as `include`, `set`; the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `NoOp.cmake`, `NoUnwind.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`, `UnwindBlock.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `NoOp.cmake`, `NoUnwind.cmake`, `SecondarySuccessfulConfig.cmake`, `SecondaryUnwindConfig.cmake`.

## Risks
## Risks
unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
It is loaded transitively by one of the `UnwindInclude*` drivers to validate `UNWIND_INCLUDE` semantics.
