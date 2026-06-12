# Research: sources/cmake/Modules/FindOpenSP.cmake

## Purpose
`FindOpenSP.cmake` locates the OpenSP SGML parser library, its headers, and an optional multi-byte build characteristic. It also extracts the library version from `config.h` and creates an imported target `OpenSP::OpenSP`.

## Important APIs/data structures
- Public entrypoint: `find_package(OpenSP [<version>])`.
- Result variables: `OpenSP_FOUND`, `OpenSP_VERSION`, `OpenSP_VERSION_MAJOR`, `OpenSP_VERSION_MINOR`, `OpenSP_VERSION_PATCH`, `OpenSP_INCLUDE_DIRS`, `OpenSP_LIBRARIES`.
- Cache variables/inputs: `OpenSP_INCLUDE_DIR`, `OpenSP_LIBRARY`, `OpenSP_MULTI_BYTE`.
- Imported target: `OpenSP::OpenSP`.
- Supporting variables from pkg-config: `PC_OpenSP_*`.

## Control flow
The module first tries `find_package(PkgConfig QUIET)` and `pkg_check_modules(PC_OpenSP QUIET opensp)` to gather hints. It then uses `find_path()` to locate `ParserEventGeneratorKit.h` and `find_library()` twice to locate release and debug variants under several possible names. `SelectLibraryConfigurations.cmake` combines those variants into the effective `OpenSP_LIBRARY`.

If an include directory was found and contains `config.h`, the module extracts `SP_VERSION` with `file(STRINGS)` and regex parsing, then derives major/minor/patch fields. It also calls `check_cxx_symbol_exists(SP_MULTI_BYTE ... OpenSP_MULTI_BYTE)` to detect whether consumers must define `SP_MULTI_BYTE`.

Finally, `find_package_handle_standard_args()` validates `OpenSP_LIBRARY` and `OpenSP_INCLUDE_DIR`. On success, the module fills `OpenSP_INCLUDE_DIRS`, creates `OpenSP::OpenSP`, and sets imported locations for generic, release, and debug configurations.

## Dependencies
- `FindPkgConfig.cmake` for optional `.pc` metadata hints.
- `SelectLibraryConfigurations.cmake` for release/debug library selection.
- `CheckCXXSymbolExists.cmake` for `SP_MULTI_BYTE`.
- `FindPackageHandleStandardArgs.cmake` and `FeatureSummary.cmake`.

## Integration points
- Intended use is `find_package(OpenSP)` followed by `target_link_libraries(... PRIVATE OpenSP::OpenSP)`.
- Consumers may inspect `OpenSP_MULTI_BYTE` and define `SP_MULTI_BYTE` consistently with the found library build.
- Package metadata is registered through `set_package_properties()` for feature summaries.

## Risks
- Version and multi-byte detection both depend on `config.h` being present in the include directory layout the module expects.
- The module recognizes many historical library names; mismatched distro naming outside that list will fail detection.
- `OpenSP_MULTI_BYTE` is stored as an advanced cache variable, so stale configuration state is possible if the installation changes.

## Test/build signals
- Successful `find_path` and `find_library` resolution are the primary build signals.
- `config.h` parsing provides version signals.
- `check_cxx_symbol_exists()` provides an ABI/compile-definition compatibility signal for multi-byte support.
- Creation of `OpenSP::OpenSP` with imported debug/release locations indicates a fully usable discovery result.
