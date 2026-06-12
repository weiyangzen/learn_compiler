# Research: sources/cmake/Modules/FindJPEG.cmake

## Purpose
`FindJPEG.cmake` resolves the `libjpeg` development package and presents it through standard CMake variables plus the `JPEG::JPEG` imported target. It also supports split debug and release library variants.

## Important APIs/Data Structures
Key outputs are `JPEG_FOUND`, `JPEG_VERSION`, `JPEG_INCLUDE_DIRS`, `JPEG_LIBRARIES`, `JPEG_INCLUDE_DIR`, `JPEG_LIBRARY_RELEASE`, `JPEG_LIBRARY_DEBUG`, and the compatibility variable `JPEG_LIBRARY`. Internally, the module builds `jpeg_names` and `jpeg_names_debug` lists before calling `select_library_configurations(JPEG)`.

## Control Flow
The module first locates `jpeglib.h`, then constructs candidate library basenames such as `jpeg`, `jpeg-static`, `libjpeg`, and debug-suffixed variants. If the legacy `JPEG_LIBRARY` cache entry is not already set, it searches release and debug libraries separately and normalizes them through `SelectLibraryConfigurations.cmake`. Version discovery is header-driven: it scans `jpeglib.h` plus distro-specific `jconfig*.h` locations used by Fedora and Debian layouts, looking for `JPEG_LIB_VERSION`. `find_package_handle_standard_args()` then validates the resolved include and library paths. On success, the module creates `JPEG::JPEG` and fills generic or configuration-specific imported locations.

## Dependencies
It depends on `SelectLibraryConfigurations.cmake` and `FindPackageHandleStandardArgs.cmake`. Version extraction uses `file(GLOB)` and `file(STRINGS)` rather than executing any external tool.

## Integration Points
Downstream code is expected to link `JPEG::JPEG` or use `JPEG_INCLUDE_DIRS` and `JPEG_LIBRARIES`. Other finder modules, such as `FindJasper.cmake`, can consume `JPEG_LIBRARIES` as an optional transitive dependency.

## Risks
Version detection depends on header layout conventions and may fail on unconventional packaging even when the library is usable. The module does not verify linkability beyond path discovery, so ABI mismatches between headers and libraries are possible. The deprecated `JPEG_LIBRARY` variable can also hide whether the chosen artifact is configuration-specific.

## Test/Build Signals
The strongest signals are successful header and library resolution plus optional extraction of `JPEG_LIB_VERSION`. Split debug/release hits are reflected directly in the imported target configuration properties.
