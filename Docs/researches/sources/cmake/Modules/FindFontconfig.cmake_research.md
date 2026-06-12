# Research: sources/cmake/Modules/FindFontconfig.cmake

## Purpose
`FindFontconfig.cmake` finds the Fontconfig library, extracts compile options and version data, and creates the imported target `Fontconfig::Fontconfig`.

## Important APIs/data structures
- Result variables: `Fontconfig_FOUND`, `Fontconfig_VERSION`, `Fontconfig_LIBRARIES`, `Fontconfig_INCLUDE_DIRS`, `Fontconfig_COMPILE_OPTIONS`.
- Cache variables: `Fontconfig_INCLUDE_DIR`, `Fontconfig_LIBRARY`.
- Imported target: `Fontconfig::Fontconfig`.
- Pkg-config state: `PKG_FONTCONFIG_*`.

## Control flow
The module enables `CMP0159`, then asks pkg-config for hints, compiler flags, and version. It searches for `fontconfig/fontconfig.h` and the library, and if pkg-config did not provide a version it parses `FC_MAJOR`, `FC_MINOR`, and `FC_REVISION` macros from the header. It validates required variables and version with `find_package_handle_standard_args()`, creates `Fontconfig::Fontconfig` as an imported library with compile options and include directories, marks cache entries advanced, and copies the found library/include data into public result variables.

## Dependencies
- `PkgConfig`
- `FindPackageHandleStandardArgs`

## Integration points
- Downstream targets can link to `Fontconfig::Fontconfig` or manually consume `Fontconfig_COMPILE_OPTIONS`.
- Designed for systems where pkg-config is helpful but not strictly required.

## Risks
- The imported target sets include dirs and compile options, but not an explicit `INTERFACE_LINK_LIBRARIES`; consumers rely on `IMPORTED_LOCATION`.
- Version parsing from headers can disagree with the located library if the install tree is inconsistent.

## Test/build signals
- `Fontconfig_FOUND`, parsed or pkg-config-provided version, and `Fontconfig::Fontconfig` creation indicate success.
- `Fontconfig_COMPILE_OPTIONS` being non-empty is a useful signal on platforms where Fontconfig requires extra flags.
