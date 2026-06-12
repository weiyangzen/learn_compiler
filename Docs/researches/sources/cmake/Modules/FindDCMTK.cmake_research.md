# Research: sources/cmake/Modules/FindDCMTK.cmake

## Purpose
`FindDCMTK.cmake` finds the DCMTK DICOM toolkit across both modern installs that ship `DCMTKConfig.cmake` and older installs that require manual library/header discovery.

## Important APIs/data structures
- Result variables: `DCMTK_FOUND`, `DCMTK_INCLUDE_DIRS`, `DCMTK_LIBRARIES`, compatibility `DCMTK_INCLUDE_DIR`.
- Hint variable: `DCMTK_DIR`.
- Two-phase behavior: config-mode `find_package(DCMTK QUIET NO_MODULE)` first, then manual fallback.
- Per-library cache variables: `DCMTK_<lib>_LIBRARY_RELEASE`, `DCMTK_<lib>_LIBRARY_DEBUG`.
- Per-component include variables: `DCMTK_<dir>_INCLUDE_DIR`.

## Control flow
The module first normalizes `DCMTK_DIR` to `/usr` if unset or obviously wrong, then attempts config-mode discovery and returns early when `DCMTK_LIBRARIES` and `DCMTK_INCLUDE_DIRS` are populated. If that fails, it restores `DCMTK_DIR`, prepends `${DCMTK_DIR}/lib` to `CMAKE_PREFIX_PATH`, and manually searches a fixed list of DCMTK libraries in release/debug variants. It adds thread libraries when `oflog` is present, handles build-tree installs by loading `DCMTK_SOURCE_DIR` from `CMakeCache.txt`, maps each logical component to a representative header for `find_path()`, aggregates include roots, appends platform-specific link deps like `netapi32`/`wsock32`, then validates the full set of include directories and libraries. On Unix non-Apple systems it additionally compiles a header-compatibility probe to decide whether `DCMTK_DEFINITIONS` must include `HAVE_CONFIG_H`.

## Dependencies
- `find_package(Threads)`
- `FindPackageHandleStandardArgs`
- `CheckIncludeFiles.cmake`
- `load_cache()` on build-tree layouts

## Integration points
- Supports mixed ecosystems where some DCMTK versions provide config packages and others do not.
- Exposes plain include/library variables that downstream code can wrap in an imported target if needed.
- Reads source/build tree metadata, so it works against unpacked or locally built DCMTK trees as well as installs.

## Risks
- The fallback library list is hard-coded and may lag upstream DCMTK component changes.
- It mutates `CMAKE_PREFIX_PATH`, which can affect later searches in the same configure run.
- Header aggregation is heuristic and can duplicate or mis-order include roots across unusual layouts.
- The manual fallback does not model modern target usage requirements as precisely as upstream `DCMTKConfig.cmake`.

## Test/build signals
- Phase-1 success is an immediate return with populated config-mode variables.
- Fallback success requires all representative include dirs plus at least one resolved library list entry set satisfying `find_package_handle_standard_args()`.
- `DCMTK_HAVE_CONFIG_H_OPTIONAL` and `DCMTK_DEFINITIONS` are build-compatibility signals for Debian-packaged 3.6.0-era header quirks.
