# Research: sources/cmake/Modules/FindEXPAT.cmake

## Purpose
`FindEXPAT.cmake` finds Expat headers and libraries, supports static-library preference, derives version information from `expat.h`, and creates the `EXPAT::EXPAT` imported target.

## Important APIs/data structures
- Result variables: `EXPAT_FOUND`, `EXPAT_VERSION`, `EXPAT_INCLUDE_DIRS`, `EXPAT_LIBRARIES`.
- Hint variable: `EXPAT_USE_STATIC_LIBS`.
- Cache variables: `EXPAT_INCLUDE_DIR`, `EXPAT_LIBRARY`, `EXPAT_LIBRARY_RELEASE`, `EXPAT_LIBRARY_DEBUG`.
- Imported target: `EXPAT::EXPAT`.

## Control flow
The module optionally seeds search hints from pkg-config, finds `expat.h`, builds candidate library-name lists including Windows naming variants and static-preference suffix ordering, then temporarily overrides `CMAKE_FIND_LIBRARY_PREFIXES` and `CMAKE_FIND_LIBRARY_SUFFIXES` to control library resolution. It finds release/debug libraries, collapses them with `SelectLibraryConfigurations`, parses `XML_MAJOR/MINOR/MICRO_VERSION` macros from `expat.h`, validates with `find_package_handle_standard_args()`, and creates `EXPAT::EXPAT` with config-specific imported locations and `XML_STATIC` when static linking is requested.

## Dependencies
- `PkgConfig`
- `SelectLibraryConfigurations.cmake`
- `FindPackageHandleStandardArgs`

## Integration points
- Downstream projects can link to `EXPAT::EXPAT`.
- Static-library preference is exposed as a pre-find hint, making it usable in toolchain or packaging logic.

## Risks
- Library-prefix/suffix mutation is global within the module body; restoring it correctly is essential.
- Version detection assumes header and library originate from the same Expat installation.
- Static behavior differs slightly by platform, especially on Windows.

## Test/build signals
- `EXPAT_FOUND`, non-empty include/library variables, and existence of `EXPAT::EXPAT` indicate success.
- Parsed `EXPAT_VERSION` is a useful sanity signal that header discovery was real, not just path noise.
