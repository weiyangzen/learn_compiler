# Research: sources/cmake/Modules/FindLibArchive.cmake

## Purpose
`FindLibArchive.cmake` resolves the `libarchive` library and headers, extracts a version string from `archive.h`, and publishes a `LibArchive::LibArchive` imported target.

## Important APIs/Data Structures
Important outputs are `LibArchive_FOUND`, `LibArchive_VERSION`, `LibArchive_INCLUDE_DIRS`, `LibArchive_LIBRARIES`, `LibArchive_INCLUDE_DIR`, `LibArchive_LIBRARY`, and the imported target `LibArchive::LibArchive`. Internally, `_LibArchive_VERSION_REGEX` captures several historical macro formats used by libarchive.

## Control Flow
The module first searches for `archive.h` and the `archive`/`libarchive` library, including GnuWin32 registry-derived Windows hints. If the header is present, it scans `archive.h` for one of several version macro formats, including the older `ARCHIVE_LIBRARY_VERSION` and the newer `ARCHIVE_VERSION_ONLY_STRING`, then normalizes the match into a `major.minor.patch` string. `find_package_handle_standard_args()` validates the header and library pair, after which the module fills `LibArchive_INCLUDE_DIRS` and `LibArchive_LIBRARIES` and creates `LibArchive::LibArchive` with imported location and include directories.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` and optionally on Windows registry data for GnuWin32 install hints.

## Integration Points
Consumers are expected to link `LibArchive::LibArchive` or use the raw include/library variables. The finder is intentionally narrow and does not model libarchive’s optional compression backends separately.

## Risks
The module does not perform compile or link probes beyond `find_library()`, so it trusts the discovered file paths. Version extraction only works when the expected macros are present in `archive.h`. The explicit `unset(LIBARCHIVE_FOUND)` cleanup is a legacy quirk that suggests older compatibility baggage.

## Test/Build Signals
The practical signals are discovery of `archive.h`, a matching library file, and a parsable version macro from the header. Imported target creation is the final success side effect.
