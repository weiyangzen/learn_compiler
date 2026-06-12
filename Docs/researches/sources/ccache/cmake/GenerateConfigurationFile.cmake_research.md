# Research: sources/ccache/cmake/GenerateConfigurationFile.cmake

## Purpose
This module probes platform capabilities and generates the build-time `config.h` header consumed across the ccache codebase.

## Important APIs/Data Structures
- Probe families: `CheckIncludeFile`, `CheckFunctionExists`, `CheckStructHasMember`, `CheckCXXSourceCompiles`.
- Generated feature variables such as `HAVE_UNISTD_H`, `HAVE_COPY_FILE_RANGE`, `HAVE_STRUCT_STAT_ST_MTIM`, `HAVE_AVX2`, and `INODE_CACHE_SUPPORTED`.
- Generated output: `${CMAKE_BINARY_DIR}/config.h` from `cmake/config.h.in`.

## Control Flow
The module iterates over lists of headers and functions to synthesize `HAVE_*` variables, runs targeted struct-member and AVX2 compile checks, sets platform-specific feature macros like `_WIN32_WINNT` and `_DARWIN_C_SOURCE`, derives `INODE_CACHE_SUPPORTED`, converts install paths into escaped native-path strings, and finally runs `configure_file`.

## Dependencies
It depends on standard CMake check modules and on install-directory variables such as `CMAKE_INSTALL_FULL_LIBEXECDIR` and `CMAKE_INSTALL_FULL_SYSCONFDIR`.

## Integration Points
- `StandardSettings.cmake` force-includes the generated `config.h` into all compilations.
- Feature gates like `INODE_CACHE_SUPPORTED` influence source selection in `src/ccache/CMakeLists.txt`.

## Risks
Platform probing is compile-environment sensitive, so cross-compilation or unusual sysroots can produce misleading feature results. The generated escaped paths also assume fixed-size binary patch regions elsewhere in the release tooling.

## Test/Build Signals
Successful configure with expected `HAVE_*` values and a generated `config.h` are the direct signals. Conditional source inclusion and feature-specific compilation validate the result indirectly.
