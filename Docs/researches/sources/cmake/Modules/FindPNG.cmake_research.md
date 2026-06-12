# Research: sources/cmake/Modules/FindPNG.cmake

## Purpose
`FindPNG.cmake` locates libpng, ensures zlib is available, derives the libpng version from `png.h`, and exports the imported target `PNG::PNG`.

## Important APIs/data structures
- Public entrypoint: `find_package(PNG [<version>])`.
- Result variables: `PNG_FOUND`, `PNG_VERSION`, `PNG_INCLUDE_DIRS`, `PNG_LIBRARIES`, `PNG_DEFINITIONS`.
- Backward-compatible vars: `PNG_LIBRARY`, `PNG_INCLUDE_DIR`, `PNG_VERSION_STRING`.
- Imported target: `PNG::PNG`.
- Internal discovery vars:
  - `PNG_PNG_INCLUDE_DIR`
  - `PNG_LIBRARY_RELEASE`, `PNG_LIBRARY_DEBUG`
  - version-suffix lists for historical libpng naming.

## Control flow
The module first finds `ZLIB`, because libpng success is gated on it. It then constructs include path suffixes (`include/libpng`, `include/libpng16`, etc.) and uses `find_path()` for `png.h`. Library names are assembled from base names plus version suffixes and debug suffixes, optionally narrowed by requested version.

If `PNG_LIBRARY` is not already preset, the module searches release and debug variants and resolves them through `SelectLibraryConfigurations.cmake`. On success it populates include and link variables, appending `ZLIB_LIBRARY` and, for static Linux archives, `m`. For Cygwin static builds it sets `PNG_DEFINITIONS` / `PNG_STATIC`.

It then constructs `PNG::PNG` with include directories, compile definitions, imported locations, and a link dependency on `ZLIB::ZLIB`. Finally, it parses `PNG_LIBPNG_VER_STRING` from `png.h` and validates the package with `find_package_handle_standard_args()`.

## Dependencies
- `FindZLIB.cmake`.
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs.cmake`.

## Integration points
- Consumers are expected to link `PNG::PNG`, which already carries the zlib dependency.
- Requested package versions influence which historical library suffixes are searched.
- Static Linux and Cygwin builds get extra platform-specific link/compile adjustments.

## Risks
- Version matching is based on filename suffix heuristics before header parsing, so nonstandard packaging may evade the search.
- The module still maintains compatibility paths for many historic libpng naming conventions, increasing branch complexity.
- It assumes libpng headers include zlib headers directly and therefore always appends zlib include paths.

## Test/build signals
- `ZLIB_FOUND` is a hard prerequisite signal.
- `find_path(PNG_PNG_INCLUDE_DIR png.h)` and the resolved library variables are the main discovery signals.
- `png.h` parsing provides the package version signal.
- Imported target construction indicates the module has enough data for direct build integration.
