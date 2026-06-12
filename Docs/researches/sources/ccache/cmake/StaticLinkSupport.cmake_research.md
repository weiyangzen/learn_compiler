# Research: sources/ccache/cmake/StaticLinkSupport.cmake

## Purpose
This module configures an opt-in, mostly static linking strategy for dependent libraries, defaulting to on for Windows builds.

## Important APIs/Data Structures
- Option: `STATIC_LINK`.
- Output variables and flags: `CMAKE_LINK_SEARCH_START_STATIC`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_MSVC_RUNTIME_LIBRARY`, `CCACHE_EXTRA_LIBS`.
- Compiler-specific extra link flags for MinGW and Clang.

## Control Flow
If `STATIC_LINK` is disabled the module returns immediately. Otherwise it forces static library lookup behavior and then branches for Windows versus non-Windows, further distinguishing MSVC from GNU/Clang-family toolchains to set runtime or libstdc++/libgcc flags.

## Dependencies
It depends on later consumers honoring `CCACHE_EXTRA_LIBS` and on the target toolchain having static variants of the requested runtimes.

## Integration Points
- `src/ccache/CMakeLists.txt` links `CCACHE_EXTRA_LIBS` into `ccache_framework` when populated.
- `StdAtomic.cmake` also consults `STATIC_LINK` to prefer `libatomic.a`.

## Risks
Static-link behavior is highly platform-sensitive and can fail due to missing runtime archives or incompatible linkers. The module intentionally mixes static and dynamic flags on MinGW, which is pragmatic but subtle.

## Test/Build Signals
Successful link completion and portable standalone binaries are the expected signals. Failures typically appear during final link rather than configure.
