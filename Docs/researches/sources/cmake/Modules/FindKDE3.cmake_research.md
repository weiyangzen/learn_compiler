# Research: sources/cmake/Modules/FindKDE3.cmake

## Purpose
`FindKDE3.cmake` is a legacy bootstrapper for KDE 3 application builds. It discovers a Qt3/X11/KDE3 toolchain, sets global compiler flags that match historical KDE expectations, and includes `KDE3Macros.cmake` for code-generation helpers.

## Important APIs/Data Structures
Important outputs are `KDE3_FOUND`, `KDE3_INCLUDE_DIR`, `KDE3_INCLUDE_DIRS`, `KDE3_KDECORE_LIBRARY`, `KDE3_LIB_DIR`, `KDE3_DEFINITIONS`, `KDECONFIG_EXECUTABLE`, `KDE3_DCOPIDL_EXECUTABLE`, `KDE3_DCOPIDL2CPP_EXECUTABLE`, and `KDE3_KCFGC_EXECUTABLE`. The module also defines the `KDE3_PRINT_RESULTS` macro for status reporting.

## Control Flow
The file starts with platform guards: required builds fail on non-UNIX systems, and the module exits early if Qt4 is already active because Qt3/KDE3 and Qt4 are considered incompatible in one project. It forces multithreaded Qt, runs `find_package(Qt3)` and `find_package(X11)`, then searches for `kde-config`. If `kde-config --version` reports KDE 3, the module captures its prefix and uses that to guide header, library, and utility discovery. Success requires the KDE include directory, core library directory, and three code-generation executables. Once found, the module mutates global compiler flags and definitions for GNU-like compilers on Linux and BSD, includes `KDE3Macros.cmake`, prints results, and raises a fatal error when required inputs are missing.

## Dependencies
It depends directly on `FindQt3`, `FindX11`, `KDE3Macros.cmake`, and several external tools from a KDE3 installation. It also invokes `execute_process()` to query `kde-config`.

## Integration Points
The module publishes include directories and definitions for immediate use by the current directory scope, and the included macro file provides the real KDE3 build helpers. It expects the larger build to accept global flag mutation instead of target-local usage requirements.

## Risks
This module is highly legacy-oriented. It modifies `CMAKE_C_FLAGS` and `CMAKE_CXX_FLAGS` globally, assumes obsolete compiler behavior, and contains hard-coded installation prefixes. Because it does not create imported targets, modern target-based consumers cannot isolate these usage requirements cleanly.

## Test/Build Signals
The build-health signals are the presence of `kde-config`, a KDE3-looking version string, the core include/library paths, and the `dcopidl`, `dcopidl2cpp`, and `kconfig_compiler` tools. The printed status summary is effectively the module’s main diagnostic surface.
