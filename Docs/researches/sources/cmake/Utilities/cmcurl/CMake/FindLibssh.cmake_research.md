# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibssh.cmake

## Purpose
This module discovers libssh and exports it as `CURL::libssh`, including static-linking and Windows-specific support adjustments.

## Important APIs/Data Structures
Inputs are `LIBSSH_INCLUDE_DIR`, `LIBSSH_LIBRARY`, and `LIBSSH_USE_STATIC_LIBS`. Outputs are `LIBSSH_FOUND`, `LIBSSH_VERSION`, `_libssh_*` variables, and `CURL::libssh`.

## Control Flow
The script first tries pkg-config, optionally harvesting static cflags and library lists. If that fails, it manually locates `libssh/libssh.h`, chooses library names based on static mode, extracts version components from `libssh_version.h`, validates the result, appends `iphlpapi` on Windows, and creates the imported target.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and the host libssh installation. Static mode injects `-DLIBSSH_STATIC`.

## Integration Points
Consumers link `CURL::libssh` and inherit the resolved include directories, compile flags, link directories, and libraries. This module helps cmcurl enable SCP/SFTP or other libssh-backed features.

## Risks
The static and shared detection paths can yield different library names and flags, so packaging or cross-compiling environments need consistent settings. The added Windows dependency on `iphlpapi` is essential and easy to miss if bypassing the imported target.

## Test/Build Signals
Configuration messages reveal whether pkg-config or manual detection succeeded and what version was found. A true `LIBSSH_FOUND` and a created `CURL::libssh` target are the operative signals.
