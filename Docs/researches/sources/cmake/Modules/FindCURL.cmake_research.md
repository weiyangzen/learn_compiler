# Research: sources/cmake/Modules/FindCURL.cmake

## Purpose
`FindCURL.cmake` locates libcurl headers and libraries, optionally checks curl protocol/feature components, and prefers curl's own `CURLConfig.cmake` when present before falling back to manual module-mode discovery.

## Important APIs/data structures
- Result variables: `CURL_FOUND`, `CURL_VERSION`, `CURL_INCLUDE_DIRS`, `CURL_LIBRARIES`, `CURL_<component>_FOUND`.
- Hint variables: `CURL_NO_CURL_CMAKE`, `CURL_USE_STATIC_LIBS`.
- Discovery state: `PC_CURL_*` from `PkgConfig`, `CURL_SUPPORTED_PROTOCOLS`, `CURL_SUPPORTED_FEATURES`, `CURL_LIBRARY_RELEASE`, `CURL_LIBRARY_DEBUG`.
- Imported target: `CURL::libcurl`.

## Control flow
The module starts by attempting `find_package(CURL QUIET NO_MODULE)` unless `CURL_NO_CURL_CMAKE` disables config-mode lookup. If that succeeds, it validates components in config mode and returns early. Otherwise it uses `PkgConfig` to gather include/library hints and possibly supported protocol/feature metadata, searches for headers and release/debug libraries, then extracts `CURL_VERSION` from `curlver.h` or `curl.h`.

If callers requested components, the module initializes each `CURL_<component>_FOUND` to `FALSE`, then tries to populate supported protocol/feature lists either from pkg-config variables or from `curl-config --feature` / `--protocols`. Finally it validates with `find_package_handle_standard_args()` and, on success, creates `CURL::libcurl` with include dirs, config-specific imported locations, optional static compile definition `CURL_STATICLIB`, and additional link/options metadata from pkg-config.

## Dependencies
- `FindPackageHandleStandardArgs`
- `PkgConfig` and optionally `curl-config`
- `SelectLibraryConfigurations.cmake` for release/debug consolidation

## Integration points
- Supports both config-mode curl packages and legacy module-mode installations.
- Exposes `CURL::libcurl` for downstream `target_link_libraries()`.
- Component checks let projects gate optional code paths on curl capabilities without custom shelling out.

## Risks
- Component detection quality depends on pkg-config or `curl-config`; installations missing both may still link but leave feature detection incomplete.
- Config-mode and module-mode expose slightly different variable shapes, especially `CURL_LIBRARIES`/`CURL_INCLUDE_DIRS`.
- Static-link support is partial and includes Windows-specific assumptions for extra system libraries.

## Test/build signals
- Successful discovery yields `CURL::libcurl` and non-empty `CURL_LIBRARY`/`CURL_INCLUDE_DIR`.
- Version parsing from headers is a direct signal that includes match the located library tree.
- Component validation through `HANDLE_COMPONENTS` will fail configuration when required protocols/features are absent.
