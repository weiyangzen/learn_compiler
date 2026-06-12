# Research: sources/cmake/Modules/FindLibinput.cmake

## Purpose
`FindLibinput.cmake` provides a compact finder for the libinput client library used by Wayland compositors and X.Org input drivers. It emphasizes `pkg-config` metadata and exports a single imported target.

## Important APIs/Data Structures
Important outputs are `Libinput_FOUND`, `Libinput_VERSION`, `Libinput_LIBRARIES`, `Libinput_INCLUDE_DIRS`, `Libinput_COMPILE_OPTIONS`, `Libinput_LIBRARY`, `Libinput_INCLUDE_DIR`, and `Libinput::Libinput`. `PKG_Libinput_*` variables hold `pkg-config` hints.

## Control Flow
The module optionally calls `pkg_check_modules(libinput)` and immediately copies `PKG_Libinput_CFLAGS_OTHER` and `PKG_Libinput_VERSION` into public variables. It then uses the `pkg-config` include and library directories as hints for `find_path()` and `find_library()`, validates the result with `find_package_handle_standard_args()`, and creates `Libinput::Libinput` with imported location, include directories, and compile options. If found, it also populates the older raw include/library lists.

## Dependencies
It depends on `PkgConfig` and `FindPackageHandleStandardArgs.cmake`. There are no secondary compile or link probes.

## Integration Points
Downstream targets should link `Libinput::Libinput` to inherit the compile options and include path. Non-target consumers can still use `Libinput_LIBRARIES` and `Libinput_INCLUDE_DIRS`.

## Risks
The library search uses the basename `input`, which relies heavily on `pkg-config` hint directories to land on the correct library and may be less robust than an explicit `libinput` name. The module also assumes `pkg-config` compile flags are safe to expose directly without proving they match the discovered library artifact.

## Test/Build Signals
The main signals are successful `pkg-config` metadata lookup and direct discovery of the header and library. The imported target is only created when both core paths are resolved.
