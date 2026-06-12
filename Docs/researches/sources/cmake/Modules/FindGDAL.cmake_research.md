# Research: sources/cmake/Modules/FindGDAL.cmake

## Purpose
`FindGDAL.cmake` is a deprecated module-mode finder for GDAL that locates headers and libraries, optionally consults `gdal-config`, extracts a version from headers, and creates `GDAL::GDAL`.

## Important APIs/data structures
- Result variables: `GDAL_FOUND`, `GDAL_VERSION`, `GDAL_INCLUDE_DIRS`, `GDAL_LIBRARIES`.
- Cache variables: `GDAL_INCLUDE_DIR`, `GDAL_LIBRARY`.
- Hint variables/environment: `ENV{GDAL_DIR}`, `ENV{GDAL_ROOT}`, `FindGDAL_SKIP_GDAL_CONFIG`, `GDAL_ADDITIONAL_LIBRARY_VERSIONS`.
- Imported target: `GDAL::GDAL`.

## Control flow
The module finds `gdal.h` first, then on Unix optionally searches for `gdal-config` unless explicitly skipped. If found, it parses the `--libs` output into candidate library names and search directories by handling `-l`, `-L`, and absolute-library arguments. It also constructs a large fallback list of versioned `gdalXY` names to cover CMake-built GDAL variants. After `find_library()`, it reads `GDAL_RELEASE_NAME` from `gdal_version.h` when available, emits a deprecation warning if the requested version is at least 3.5, validates via `find_package_handle_standard_args()`, and creates `GDAL::GDAL` with imported location and include directories.

## Dependencies
- `FindPackageHandleStandardArgs`
- Optional external `gdal-config`

## Integration points
- Serves legacy consumers that cannot rely on upstream `GDALConfig.cmake`.
- Exported imported target is minimal but sufficient for basic linking.

## Risks
- The module is explicitly deprecated in favor of config-mode lookup for GDAL 3.5+.
- Parsing `gdal-config --libs` is heuristic and may miss atypical link lines or dependency structure.
- Version info comes only from headers; transitive dependencies are not modeled in the imported target.

## Test/build signals
- Success requires both header and library discovery plus optional version satisfaction.
- Presence of `GDAL::GDAL` and parsed `GDAL_VERSION` indicates the discovered tree is coherent enough for normal compile/link use.
