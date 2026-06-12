# Research: sources/cmake/Modules/FindGIF.cmake

## Purpose
`FindGIF.cmake` finds the GIF library (`giflib` and historical variants), determines an approximate or exact library version from headers, and creates the imported target `GIF::GIF`.

## Important APIs/data structures
- Result variables: `GIF_FOUND`, `GIF_VERSION`, `GIF_INCLUDE_DIRS`, `GIF_LIBRARIES`.
- Cache variables: `GIF_INCLUDE_DIR`, `GIF_LIBRARY`.
- Hint source: `ENV{GIF_DIR}`.
- Imported target: `GIF::GIF`.
- Internal capability flag: `GIF_GifFileType_UserData`.

## Control flow
The module locates `gif_lib.h`, then searches for the library under several historical names. If headers are present, it pushes check state, sets include requirements, and first tries to parse `GIFLIB_MAJOR/MINOR/RELEASE` macros for exact versioning. If those macros are absent, it falls back to `check_struct_has_member(GifFileType UserData ...)` to distinguish old version families and sets `GIF_VERSION` to `4` or `3`. It validates with `find_package_handle_standard_args()` and, when found, creates `GIF::GIF` with include directories and imported location.

## Dependencies
- `FindPackageHandleStandardArgs`
- `CMakePushCheckState.cmake`
- `CheckStructHasMember.cmake`

## Integration points
- Downstream code can consume `GIF::GIF` or the classic variable pair.
- The version heuristic supports consumers with minimum-version checks even across older giflib generations.

## Risks
- Version detection for pre-4.1.6 giflib is intentionally coarse and based on structural heuristics.
- Search names cover many historical variants, which can accidentally match stale compatibility libraries in mixed environments.

## Test/build signals
- `GIF_FOUND`, `GIF_VERSION`, and `GIF::GIF` creation are the module’s main success indicators.
- The struct-member probe is a compile-time compatibility signal for very old installations.
