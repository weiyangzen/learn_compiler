# Research: sources/cmake/Modules/FindFreetype.cmake

## Purpose
`FindFreetype.cmake` locates FreeType headers and libraries, handles its split include layout, derives a semantic version, and creates the imported target `Freetype::Freetype`.

## Important APIs/data structures
- Result variables: `Freetype_FOUND`, `Freetype_VERSION`, `FREETYPE_INCLUDE_DIRS`, `FREETYPE_LIBRARIES`.
- Hint source: `ENV{FREETYPE_DIR}` and GTKMM registry/env paths.
- Cache variables: `FREETYPE_INCLUDE_DIR_ft2build`, `FREETYPE_INCLUDE_DIR_freetype2`, `FREETYPE_LIBRARY_RELEASE`, `FREETYPE_LIBRARY_DEBUG`.
- Imported target: `Freetype::Freetype`.

## Control flow
The module sets up shared search hints, then separately finds the `ft2build.h` root and the `freetype/config/ftheader.h` root because FreeType headers are intentionally split. It finds release/debug libraries unless `FREETYPE_LIBRARY` was manually set, normalizing the latter on Windows. If both include roots exist, it builds `FREETYPE_INCLUDE_DIRS`, deduplicates them, selects a canonical `freetype.h` path, parses `FREETYPE_MAJOR/MINOR/PATCH`, validates with `find_package_handle_standard_args()`, and creates `Freetype::Freetype` with configuration-specific imported locations.

## Dependencies
- `SelectLibraryConfigurations.cmake`
- `FindPackageHandleStandardArgs`

## Integration points
- Downstream code should prefer `Freetype::Freetype` when available.
- Handles the nontrivial FreeType include model so consumer code can simply use `FREETYPE_INCLUDE_DIRS`.

## Risks
- The include-path logic depends on common layout conventions; custom package layouts can still confuse it.
- Header-derived version can mismatch the resolved library in mixed installations.
- No pkg-config or config-mode support means the module relies entirely on path heuristics.

## Test/build signals
- `Freetype_FOUND` requires both include directories and at least one library resolution path.
- Version parsing from `freetype.h` is an immediate sanity signal for the discovered header tree.
