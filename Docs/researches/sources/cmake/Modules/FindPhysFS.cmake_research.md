# Research: sources/cmake/Modules/FindPhysFS.cmake

## Purpose
`FindPhysFS.cmake` is a compact finder for the PhysicsFS library, resolving its main header and library path.

## Important APIs/data structures
- Public entrypoint: `find_package(PhysFS)`.
- Result variable: `PhysFS_FOUND`.
- Cache variables: `PHYSFS_INCLUDE_DIR`, `PHYSFS_LIBRARY`.
- Hint variable: environment `PHYSFSDIR`.

## Control flow
The module runs `find_path()` for `physfs.h` and `find_library()` for `physfs`, using `PHYSFSDIR` hints, a few suffixes, and macOS/framework-style fallback roots under `/Library/Frameworks`, `~/Library/Frameworks`, and `/opt`. It then delegates final success computation to `find_package_handle_standard_args()`.

## Dependencies
- `FindPackageHandleStandardArgs.cmake`.
- No helper modules or imported targets.

## Integration points
- Consumers receive raw include/library variables and must create their own target abstraction if desired.
- The module is intentionally minimal, so it fits older projects expecting classic cache variables.

## Risks
- It does not expose version information or imported targets.
- Search coverage is narrow and may miss distro-specific layouts.
- No validation beyond path existence is performed.

## Test/build signals
- Successful header and library lookup are the only substantive signals.
- `find_package_handle_standard_args(PhysFS ...)` maps those lookups into the final found state.
