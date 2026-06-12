# Research: sources/ccache/src/third_party/win32-compat/CMakeLists.txt

## Purpose
This CMake file defines the `win32_compat` static library that packages Windows compatibility shims used by ccache on Windows-oriented builds.

## Important APIs/Data Structures
- `add_library(win32_compat STATIC EXCLUDE_FROM_ALL win32/mktemp.c)` creates the compatibility target with `mktemp.c` always present.
- `target_sources(win32_compat PRIVATE win32/getopt.c)` conditionally adds getopt support for MSVC.
- `target_compile_definitions(win32_compat PUBLIC STATIC_GETOPT)` exposes a build flag needed by `getopt.h`.
- `target_include_directories(win32_compat INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}")` publishes the third-party include root to dependents.

## Control Flow
Configuration starts by creating the static library from `win32/mktemp.c`. If `MSVC` is true, the file adds `win32/getopt.c`, exports `STATIC_GETOPT`, and suppresses warning `C5105` caused by Windows SDK headers under `/Zc:preprocessor`. Include directories are then exposed to all consumers through an interface include path.

## Dependencies
This file depends on CMake itself plus the local source files `win32/mktemp.c` and, on MSVC, `win32/getopt.c`. The warning suppression explicitly assumes MSVC and Windows SDK header behavior.

## Integration Points
Targets that need BSD-style temporary-file creation or getopt compatibility on Windows link against `win32_compat` and inherit the include directory. The public `STATIC_GETOPT` definition aligns with the import/export logic in `win32/getopt.h`.

## Risks
Because the target is `EXCLUDE_FROM_ALL`, consumers must link it explicitly or it will not be built. The getopt shim is MSVC-only here, so non-MSVC Windows toolchains rely on other getopt availability. The hard-coded warning suppression is targeted and useful, but it can hide SDK-header noise that might matter if compiler behavior changes.

## Test/Build Signals
The main signal is whether Windows/MSVC builds configure and link successfully when code includes `<win32/...>` headers. Runtime validation is indirect through Windows-only tests such as the `bsd_mkstemps` unit test and any command-line parsing paths that depend on getopt when built with MSVC.
