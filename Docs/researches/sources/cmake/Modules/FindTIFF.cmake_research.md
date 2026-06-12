# Research: sources/cmake/Modules/FindTIFF.cmake

## Purpose
This module finds libtiff and optionally libtiffxx, preferring an upstream `TiffConfig.cmake` package when available and falling back to manual header/library probing otherwise. It also constructs imported targets that normalize usage across discovery paths.

## Important APIs/Data Structures
- Result variables: `TIFF_FOUND`, `TIFF_VERSION`, `TIFF_INCLUDE_DIRS`, `TIFF_LIBRARIES`, `TIFF_CXX_FOUND`.
- Imported targets: `TIFF::TIFF` and optional `TIFF::CXX`.
- Component handling for `CXX`.
- `SelectLibraryConfigurations.cmake` for release/debug collapsing.

## Control Flow
The module first translates version and component requests into `_TIFF_args` and tries `find_package(Tiff CONFIG QUIET ...)`. If that succeeds, it adapts upstream targets into the expected `TIFF::*` interface and synthesizes legacy variables from target properties. If config-mode discovery fails, it falls back to `find_path`, library name lists, version parsing from `tiffvers.h`, optional `TIFFXX` lookup, then `find_package_handle_standard_args`. In both branches it creates imported targets when discovery succeeds.

## Dependencies
- `FindPackageHandleStandardArgs`.
- `SelectLibraryConfigurations.cmake`.
- Upstream `Tiff` package exports when installed.
- `tiffvers.h` for version parsing in fallback mode.

## Integration Points
Projects can depend on stable imported targets even if the system provides only classic library files. The module also mirrors component results into `TIFF_<component>_FOUND` for consumers that branch on optional `CXX` support.

## Risks
The config-package adaptation is property-sensitive and must account for implib/location differences across generators and platforms. The fallback path assumes conventional library names and header layouts. On Windows, release/debug mismatches can silently change link behavior if only one variant is present.

## Test/Build Signals
Success is gated by `find_package_handle_standard_args(TIFF ...)` with component handling enabled. Version extraction from `tiffvers.h`, presence of `TIFFXX_LIBRARY` for non-MSVC `CXX`, and existence of imported target locations are the main build signals.
