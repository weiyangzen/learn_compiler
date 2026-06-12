# Research: sources/cmake/Modules/FindKDE4.cmake

## Purpose
`FindKDE4.cmake` is a thin bootstrap layer for KDE4. Rather than performing the full dependency search itself, it locates `kde4-config`, derives the KDE data directory, extends `CMAKE_MODULE_PATH`, and then delegates the real work to `FindKDE4Internal.cmake`.

## Important APIs/Data Structures
Its key variables are `KDE4_KDECONFIG_EXECUTABLE`, `KDE4_DATA_DIR`, and `KDE4_FOUND`. It also temporarily derives `_KDEDIRS`, `_quiet`, and `_req` to pass environment and `find_package()` state through to the internal finder.

## Control Flow
The module first refuses to proceed if a Qt3 build is already active, mirroring the incompatibility rules from the KDE3 side. It normalizes the `KDEDIRS` environment variable to CMake path syntax, searches for `kde4-config` under the install prefix, `KDEDIRS`, `/opt/kde4`, and the active root path, then handles two modes. During cross-compilation it avoids executing `kde4-config` and infers `KDE4_DATA_DIR` from the executable’s location. In native builds it runs `kde4-config --path data`, converts the result, and searches those data directories for `cmake/modules/FindKDE4Internal.cmake`. If the data directory is resolved, the module appends its module path and invokes `find_package(KDE4Internal ... NO_POLICY_SCOPE)`. Otherwise it either fails or sets `KDE4_FOUND` to `FALSE`.

## Dependencies
It depends on `kde4-config`, `FindKDE4Internal.cmake`, `execute_process()`, and the `KDEDIRS` environment variable. The actual dependency-heavy resolution is intentionally outsourced.

## Integration Points
The main integration point is the `CMAKE_MODULE_PATH` mutation that makes KDE4’s bundled internal CMake modules visible. Any build logic expecting KDE4 support ultimately depends on what `FindKDE4Internal` exports.

## Risks
This module openly acknowledges a cross-compiling weakness: even if it finds `kde4-config`, running it may not make sense for the target environment. Because most logic is delegated, failures often stem from missing or mismatched KDE4 data directories rather than the executable itself. Like the KDE3 module, it is legacy infrastructure rather than modern target-first packaging.

## Test/Build Signals
The primary signals are discovery of `kde4-config` and successful resolution of `cmake/modules/FindKDE4Internal.cmake` inside a KDE data directory. A successful delegated `find_package(KDE4Internal)` is the final build signal.
