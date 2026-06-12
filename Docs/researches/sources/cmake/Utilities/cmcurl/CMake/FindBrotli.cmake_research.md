# Research: sources/cmake/Utilities/cmcurl/CMake/FindBrotli.cmake

## Purpose
This find-module locates Brotli decode support for cmcurl and normalizes the result into a `CURL::brotli` imported target. It supports both pkg-config discovery and manual header/library searches.

## Important APIs/Data Structures
Key inputs are `BROTLI_INCLUDE_DIR`, `BROTLICOMMON_LIBRARY`, `BROTLIDEC_LIBRARY`, and `BROTLI_USE_STATIC_LIBS`. Key outputs are `BROTLI_FOUND`, `BROTLI_VERSION`, internal `_brotli_*` variables, and imported target `CURL::brotli`.

## Control Flow
If explicit paths are absent and pkg-config is enabled, the module probes `libbrotlidec` and `libbrotlicommon` in order and captures include paths, libraries, and optionally static variants. Otherwise it uses `find_path` and `find_library`, validates the result with `find_package_handle_standard_args`, then defines an interface imported target carrying compile options, include directories, library directories, and link libraries.

## Dependencies
It depends on CMake’s `PkgConfig` module, `FindPackageHandleStandardArgs`, and the presence of Brotli headers/libraries on the host system. Static mode changes the candidate library names.

## Integration Points
Later cmcurl targets can link against `CURL::brotli` instead of manually threading include and library variables. The module also exposes pkg-config module metadata through `INTERFACE_LIBCURL_PC_MODULES`.

## Risks
Discovery order matters because Brotli decode depends on brotlicommon, and the module comment calls that out explicitly. Manual search mode does not extract a version, so downstream logic only knows “found” versus “not found” unless pkg-config supplied version metadata.

## Test/Build Signals
Successful configuration produces `BROTLI_FOUND` and a usable `CURL::brotli` target. Failure surfaces at configure time through `find_package_handle_standard_args`.
