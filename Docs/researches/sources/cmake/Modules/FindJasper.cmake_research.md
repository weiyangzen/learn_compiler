# Research: sources/cmake/Modules/FindJasper.cmake

## Purpose
`FindJasper.cmake` locates the JasPer image-coding toolkit, which is commonly used for JPEG-2000 handling. It exports usage information as cache variables and as the `Jasper::Jasper` imported target.

## Important APIs/Data Structures
The module publishes `Jasper_FOUND`, `Jasper_VERSION`, `JASPER_INCLUDE_DIRS`, `JASPER_LIBRARIES`, `JASPER_LIBRARY_RELEASE`, `JASPER_LIBRARY_DEBUG`, and compatibility variables such as `JASPER_FOUND` and `JASPER_VERSION_STRING`. It also reuses `SelectLibraryConfigurations.cmake` to merge config-specific library paths.

## Control Flow
The finder first locates `jasper/jasper.h`. If `JASPER_LIBRARIES` has not already been supplied, it quietly invokes `find_package(JPEG)` and then searches for release and debug JasPer libraries. `select_library_configurations(JASPER)` consolidates those paths into the generic library variable. If `jas_config.h` is present, the module extracts `JAS_VERSION` and publishes it as both `Jasper_VERSION` and the deprecated `JASPER_VERSION_STRING`. `find_package_handle_standard_args()` decides final success. When found, the module appends `JPEG_LIBRARIES` if JPEG was resolved, sets include directories, and creates a config-aware `Jasper::Jasper` imported library.

## Dependencies
It depends on `FindJPEG.cmake`, `SelectLibraryConfigurations.cmake`, and `FindPackageHandleStandardArgs.cmake`. The JPEG dependency is treated as optional and quiet, not as a hard prerequisite for declaring JasPer itself found.

## Integration Points
Downstream targets can link `Jasper::Jasper`, and they will also inherit any JPEG libraries that the module chose to append to `JASPER_LIBRARIES`. That means this finder partially models a transitive dependency chain rather than leaving it entirely to package metadata.

## Risks
The module assumes JPEG is a relevant transitive requirement when available, but it does not prove that the discovered JasPer build actually needs or matches that JPEG installation. Version extraction depends on `jas_config.h`, so some installations may be usable but versionless. Because success is path-based rather than link-tested, library/header skew remains possible.

## Test/Build Signals
The practical success signals are the presence of `jasper/jasper.h`, at least one JasPer library, and optional version parsing from `jas_config.h`. Separate debug/release libraries become visible in the imported target’s configuration map.
