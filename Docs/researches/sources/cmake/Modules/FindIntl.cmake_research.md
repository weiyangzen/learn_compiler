# Research: sources/cmake/Modules/FindIntl.cmake

## Purpose
`FindIntl.cmake` resolves gettext-style internationalization support either as a standalone `libintl` installation or as functionality already provided by the host C library. Its main job is to hide that platform split behind a stable `find_package(Intl)` interface and an `Intl::Intl` imported target.

## Important APIs/Data Structures
The module revolves around `Intl_IS_BUILT_IN`, `Intl_INCLUDE_DIR`, `Intl_LIBRARY`, `Intl_INCLUDE_DIRS`, `Intl_LIBRARIES`, and parsed version variables such as `Intl_VERSION`. The key exported integration surface is the `Intl::Intl` interface target. Internally, `_Intl_REQUIRED_VARS` switches the required-variable set depending on whether the implementation is implicit or external.

## Control Flow
The module first decides whether it can run a compile probe by checking whether C or C++ is enabled. If neither language is active, it forces `Intl_IS_BUILT_IN` to `FALSE`. Otherwise, when neither include nor library cache entries are preset, it compiles a small program that includes `libintl.h` and calls `gettext`, `dgettext`, and `dcgettext`. A successful probe marks Intl as built into libc and skips library lookup. If the probe fails, the module searches for `libintl.h` and `intl`/`libintl`, then tries to decode `LIBINTL_VERSION` from the header. `find_package_handle_standard_args()` determines success, after which the module publishes include/link variables and creates `Intl::Intl`.

## Dependencies
It depends on `CMakePushCheckState.cmake`, either `CheckCSourceCompiles.cmake` or `CheckCXXSourceCompiles.cmake`, and `FindPackageHandleStandardArgs.cmake`. It also relies on CMake policy `CMP0159` so `file(STRINGS)` updates regex match variables consistently.

## Integration Points
Consumers use `find_package(Intl)` and typically link `Intl::Intl`. This module is also adjacent to `FindGettext`, but it only resolves the runtime/library side, not the gettext tooling.

## Risks
The built-in detection is compiler-dependent and only meaningful when C or C++ is enabled. Version extraction is best-effort because glibc-style `libintl.h` commonly lacks `LIBINTL_VERSION`. When Intl is built into libc, include and library variables intentionally become empty, which downstream code must tolerate.

## Test/Build Signals
The strongest signal is the compile probe for the gettext family of functions. Secondary signals are successful header/library discovery and optional header-based version decoding.
