# Research: sources/ccache/cmake/InstallDirs.cmake

## Purpose
This module customizes GNU install directory defaults, especially on Windows where ccache wants sensible `Program Files` and `ProgramData` locations.

## Important APIs/Data Structures
- Variables manipulated: `CMAKE_INSTALL_PREFIX`, `CMAKE_INSTALL_SYSCONFDIR`, `CMAKE_INSTALL_BINDIR`, `CMAKE_INSTALL_SBINDIR`, `CMAKE_INSTALL_LIBEXECDIR`, `CMAKE_INSTALL_LIBDIR`.
- Environment lookups: `ProgramFiles`, `ProgramFiles(x86)`, `ALLUSERSPROFILE`.
- It ends by including `GNUInstallDirs`.

## Control Flow
On Windows, if defaults are still in effect, the module derives a prefix under `Program Files` or `Program Files (x86)` depending on pointer width, derives a config directory under `ProgramData`, forces empty bindir/libdir-like subpaths so installation lands directly under the prefix, and then hands off to `GNUInstallDirs`.

## Dependencies
It depends on standard CMake install variables and Windows environment conventions.

## Integration Points
- Feeds path generation in `GenerateConfigurationFile.cmake`.
- Shapes where `cmake --install` and release docs/manpages land for Windows builds.

## Risks
Forcing empty install subdirectories is unusual and can surprise packaging assumptions. Cross-building for Windows from non-Windows hosts may also produce odd defaults if the expected environment variables are absent.

## Test/Build Signals
Successful install staging with the expected prefix layout is the practical signal.
