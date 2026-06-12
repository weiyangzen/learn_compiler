# Research: sources/cmake/Modules/FindZLIB.cmake

## Purpose
This module finds zlib headers and libraries, supports optional static-library preference, parses the installed zlib version from `zlib.h`, and creates a standard imported target.

## Important APIs/Data Structures
- Result variables: `ZLIB_FOUND`, `ZLIB_VERSION`, `ZLIB_INCLUDE_DIRS`, `ZLIB_LIBRARIES`.
- Imported target: `ZLIB::ZLIB`.
- Hints: `ZLIB_ROOT`, `ZLIB_USE_STATIC_LIBS`.
- Legacy version variables such as `ZLIB_VERSION_STRING` and `ZLIB_MAJOR_VERSION`.

## Control Flow
The module warns if components are requested because zlib does not implement them. It builds a prioritized list of search strategies, optionally preferring `ZLIB_ROOT`, then searches headers and libraries with platform-specific library name sets. If static libraries are preferred, it temporarily rewrites library suffix ordering. After release/debug normalization through `SelectLibraryConfigurations.cmake`, it parses `zlib.h` for the version string, validates package success with FPHSA, and creates `ZLIB::ZLIB` using per-configuration imported locations when available.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs`.
- Standard zlib header macro `ZLIB_VERSION`.

## Integration Points
Downstream projects usually link `ZLIB::ZLIB`. Older code can still rely on `ZLIB_LIBRARY`, `ZLIB_INCLUDE_DIR`, and deprecated version variables derived from the same parsed header.

## Risks
The module mutates `CMAKE_FIND_LIBRARY_PREFIXES` and `CMAKE_FIND_LIBRARY_SUFFIXES` temporarily, which is correct but sensitive if future edits accidentally leak those changes. Static-vs-shared preference is heuristic and tied to conventional naming. Version parsing depends entirely on `zlib.h` being available and standard.

## Test/Build Signals
Signals include header discovery, release/debug library resolution, successful version parsing from `zlib.h`, and the final `find_package_handle_standard_args(ZLIB ...)` call. Imported target quality reflects whether per-config artifacts were found separately.
