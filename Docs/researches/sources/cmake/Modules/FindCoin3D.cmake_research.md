# Research: sources/cmake/Modules/FindCoin3D.cmake

## Purpose
`FindCoin3D.cmake` finds Coin3D/Open Inventor headers and libraries and exports classic variables for consumers that need the Coin scene-graph toolkit.

## Important APIs/data structures
- Result variables: `Coin3D_FOUND`, legacy `COIN3D_FOUND`.
- Cache variables: `COIN3D_INCLUDE_DIRS`, `COIN3D_LIBRARIES`.
- Platform-specific library variables: `COIN3D_LIBRARY_DEBUG`, `COIN3D_LIBRARY_RELEASE`.

## Control flow
The module branches heavily by platform. On Windows it distinguishes Cygwin from native Windows and optionally assembles an optimized/debug library list from registry-guided searches. On Apple it looks in Inventor framework-like paths and then hard-sets a framework-style library string. On other Unix systems it simply searches for `Inventor/So.h` and `Coin`. Results are validated with `find_package_handle_standard_args()`.

## Dependencies
- `FindPackageHandleStandardArgs`
- Windows registry paths for SIM Coin3D installs

## Integration points
- Produces only variables, not imported targets; downstream projects typically wrap those in an interface target manually.
- Fits legacy consumers expecting `COIN3D_INCLUDE_DIRS` and `COIN3D_LIBRARIES`.

## Risks
- Apple handling mixes `find_library()` and a manual `"-framework Coin3d"` assignment, which is fragile and not target-based.
- No pkg-config or config-mode support, so nonstandard install layouts may be missed.
- Release/debug assembly is manual and can drift from real package metadata.

## Test/build signals
- `Coin3D_FOUND` plus both `COIN3D_LIBRARIES` and `COIN3D_INCLUDE_DIRS` are required for success.
- Downstream compile/link against `Inventor/So.h` is the main build verification.
