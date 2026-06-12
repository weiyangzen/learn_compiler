# Research: sources/cmake/Modules/FindLibXml2.cmake

## Purpose
`FindLibXml2.cmake` locates the libxml2 headers, library, and optional `xmllint` executable. It combines direct filesystem search with `pkg-config` hints and can prefer static libraries when requested.

## Important APIs/Data Structures
Key outputs are `LibXml2_FOUND`, `LibXml2_VERSION`, `LIBXML2_INCLUDE_DIRS`, `LIBXML2_LIBRARIES`, `LIBXML2_DEFINITIONS`, `LIBXML2_XMLLINT_EXECUTABLE`, `XMLLINT_EXECUTABLE`, and the imported targets `LibXml2::LibXml2` and `LibXml2::xmllint`. `LibXml2_USE_STATIC_LIBS` alters library-suffix search behavior. `PC_LIBXML_*` variables hold `pkg-config` results when available.

## Control Flow
The module optionally calls `pkg_check_modules(libxml-2.0)` first and uses those include/library directories as hints. It preserves backward compatibility by mapping an old `LIBXML2_LIBRARIES` cache entry into `LIBXML2_LIBRARY` if needed. When `LibXml2_USE_STATIC_LIBS` is true, it temporarily rewrites `CMAKE_FIND_LIBRARY_SUFFIXES` to prefer static artifacts, then restores the original order after `find_library()`. The finder searches for headers, library, and `xmllint`, parses `libxml/xmlversion.h` for `LIBXML_DOTTED_VERSION`, and initializes `LIBXML2_INCLUDE_DIRS`/`LIBXML2_LIBRARIES`. If the chosen library path appears to come from the same installation that `pkg-config` described, the module appends extra include directories and compile flags from `pkg-config`. `find_package_handle_standard_args()` then decides success and drives creation of imported library and executable targets.

## Dependencies
It depends on `PkgConfig` and `FindPackageHandleStandardArgs.cmake`. Its static-library preference relies on temporary mutation of `CMAKE_FIND_LIBRARY_SUFFIXES`.

## Integration Points
Downstream code can link `LibXml2::LibXml2`, run `LibXml2::xmllint` in custom commands, or consume raw variables when target usage is not possible. The compile definitions imported from `pkg-config` are an important integration detail for feature toggles and warning suppression.

## Risks
The `pkg-config` metadata is only trusted when the discovered library path matches the `pkg-config` library directories, so mixed installations may lose compile flags even if the library is usable. The temporary suffix override is local in intent but still sensitive to surrounding state. No compile/link probe verifies that the selected headers and library are ABI-compatible.

## Test/Build Signals
The main signals are successful `pkg-config` discovery, header/library resolution, and version parsing from `xmlversion.h`. Presence of `xmllint` adds an extra executable integration point but is not required for package success.
