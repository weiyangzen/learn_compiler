# Research: sources/cmake/Modules/FindIconv.cmake

## Purpose
`FindIconv.cmake` determines whether `iconv()` support is built into the C runtime or requires an external `libiconv`, then exports a target-based abstraction that works for either case.

## Important APIs/Data Structures
The main outputs are `Iconv_FOUND`, `Iconv_IS_BUILT_IN`, `Iconv_VERSION*`, `Iconv_INCLUDE_DIRS`, `Iconv_LIBRARIES`, cache variables `Iconv_INCLUDE_DIR` and `Iconv_LIBRARY`, and imported target `Iconv::Iconv`. Important support code comes from `CMakePushCheckState.cmake` plus either `CheckCSourceCompiles.cmake` or `CheckCXXSourceCompiles.cmake`.

## Control Flow
If a C or C++ compiler is loaded, the module optionally runs a compile test that includes `<iconv.h>` and calls the core API to determine whether iconv is provided implicitly by libc on Unix. If iconv is not built in, it finds headers and libraries explicitly. It then optionally parses `_LIBICONV_VERSION` from `iconv.h`, validates success through `find_package_handle_standard_args`, and creates `Iconv::Iconv` as an interface target whose include/library requirements are either empty (built-in) or explicit.

## Dependencies
Dependencies include compiler availability for the implicit-availability test, `CMakePushCheckState.cmake`, compile-check helper modules, and `FindPackageHandleStandardArgs`.

## Integration Points
Consumers call `find_package(Iconv)` and link `Iconv::Iconv` without caring whether iconv comes from libc or from an external package. That abstraction is the main value of the module.

## Risks
The built-in detection is compile-only, not link- or runtime-validated. Some libiconv implementations use macros rather than symbols, which is why the module avoids `CheckSymbolExists`; that makes the custom source probe necessary but still heuristic. When neither C nor C++ is enabled, the module cannot detect implicit iconv and defaults to external-library behavior.

## Test/Build Signals
Success signals are a passing compile probe for built-in iconv or discovery of external header/library pairs, plus optional version extraction from `_LIBICONV_VERSION`. Failure usually means no compiler context for the probe and no explicit libiconv package, or an unusual install layout such as Alpine's subdirectory packaging.
