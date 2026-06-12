# Research: sources/cmake/Modules/FindBullet.cmake

## Purpose
`FindBullet.cmake` is a conventional CMake find-module for the Bullet physics SDK. Its job is narrow: discover the Bullet headers plus the core libraries (`BulletDynamics`, `BulletCollision`, `LinearMath`/`BulletMath`, and `BulletSoftBody`), then publish the legacy variable interface expected by callers of `find_package(Bullet)`.

## Important APIs/data structures
- `find_path(BULLET_INCLUDE_DIR ...)` locates `btBulletCollisionCommon.h`, using `BULLET_ROOT` hints and the `bullet` suffix.
- `_FIND_BULLET_LIBRARY(<var> <names...>)` wraps `find_library` with Bullet-specific hint paths such as `lib/Release`, `lib/Debug`, and Windows `out/*/libs` layouts.
- `_BULLET_APPEND_LIBRARIES(<list> <release_var>)` constructs `optimized ... debug ...` link lists when a debug variant exists.
- `find_package_handle_standard_args(Bullet ...)` is the success gate; it defines `Bullet_FOUND`.
- Output variables are `BULLET_INCLUDE_DIRS`, `BULLET_LIBRARIES`, and compatibility alias `BULLET_FOUND` via the module’s documented contract.

## Control flow
1. Define helper macros for library lookup and release/debug list assembly.
2. Resolve the include directory from `BULLET_ROOT`-derived hints.
3. Probe release and debug variants of the four expected Bullet libraries.
4. Run `find_package_handle_standard_args` with all four libraries plus the include path as required inputs.
5. If `Bullet_FOUND` is true, build `BULLET_LIBRARIES` in component order by appending release/debug entries.

The module does not branch on requested components. It always looks for the same fixed Bullet library set and treats the package as found only when all of them are available.

## Dependencies
- CMake built-ins: `find_path`, `find_library`, `mark_as_advanced`, `set`.
- `FindPackageHandleStandardArgs` from CMake’s module library.
- External installation layout assumptions for Bullet, especially `BULLET_ROOT` and common Windows build output folders.

## Integration points
- Consumed through `find_package(Bullet)`.
- Feeds legacy variable-based consumers using `BULLET_INCLUDE_DIRS` and `BULLET_LIBRARIES`.
- The module documentation shows a common adapter pattern that wraps these variables into an imported target such as `Bullet::Bullet`, but this file itself does not create imported targets.

## Risks
- The module requires all four core libraries, including `BulletSoftBody`; installations that omit SoftBody will fail even if a consumer only needs a subset.
- Search logic is path-layout driven and may miss nonstandard package manager layouts.
- Debug library detection depends on specific suffixes like `_Debug` and `_d`; alternative naming conventions are not handled.
- `BULLET_MATH_LIBRARY` accepts both `BulletMath` and `LinearMath`, which improves compatibility but can mask packaging inconsistencies.

## Test/build signals
- Successful detection is signaled by `Bullet_FOUND` from `find_package_handle_standard_args`.
- Cache/UI noise is reduced by `mark_as_advanced` on discovered libraries.
- There are no self-tests in the module; the main observable behavior is configure-time success/failure and the resulting link list contents.
