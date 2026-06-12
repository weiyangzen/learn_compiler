# Research: sources/cmake/Modules/FindCups.cmake

## Purpose
`FindCups.cmake` locates CUPS headers and library, extracts the installed CUPS version from headers, optionally enforces presence of `ippDeleteAttribute()`, and creates the imported target `Cups::Cups`.

## Important APIs/data structures
- Result variables: `Cups_FOUND`, `Cups_VERSION`, `CUPS_INCLUDE_DIRS`, legacy `CUPS_VERSION_STRING`.
- Hint variable: `CUPS_REQUIRE_IPP_DELETE_ATTRIBUTE`.
- Cache variables: `CUPS_INCLUDE_DIR`, `CUPS_LIBRARIES`.
- Imported target: `Cups::Cups`.

## Control flow
The module enables policy `CMP0159` so regex captures from `file(STRINGS)` update `CMAKE_MATCH_*`, then finds `cups/cups.h` and `libcups`. If `CUPS_REQUIRE_IPP_DELETE_ATTRIBUTE` is set, it uses `check_library_exists()` inside a pushed check state to verify that symbol. It parses version macros from `cups/cups.h`, validates required variables and version with `find_package_handle_standard_args()`, then creates `Cups::Cups` with include and link properties.

## Dependencies
- `FindPackageHandleStandardArgs`
- `CheckLibraryExists.cmake`
- `CMakePushCheckState.cmake`

## Integration points
- Downstream code can link against `Cups::Cups`.
- The optional symbol requirement allows clients with KDE-style printing assumptions to demand a minimum functional baseline.

## Risks
- Version extraction depends on header macros, so mismatched include/lib pairs can yield misleading results.
- Only the single optional symbol is tested; broader ABI/API compatibility is not checked.

## Test/build signals
- `Cups_FOUND`, `Cups_VERSION`, and `Cups::Cups` indicate successful configuration.
- When the symbol requirement is enabled, `CUPS_HAS_IPP_DELETE_ATTRIBUTE` is an explicit compatibility signal.
