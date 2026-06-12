# Research: sources/cmake/Source/QtDialog/CMakeLists.txt

## Purpose
Defines how the Qt-based `cmake-gui` frontend is configured, built, packaged, and installed across Qt 5/6 and multiple operating systems.

## Important APIs/Data Structures
- Selects the Qt major version via cache variable `CMake_QT_MAJOR_VERSION`.
- Builds `CMakeGUILib`, `CMakeGUIMainLib`, `CMakeGUIQRCLib`, and the `cmake-gui` executable.
- Lists all GUI source, header, UI, MOC, and resource inputs.
- Adds deployment/install logic for Qt plugins, app bundles, desktop files, and dependency fixups.

## Control Flow
The script first resolves a usable Qt version and optional platform extras like `WinExtras`. It then configures plugin-install helpers for macOS/Windows, builds the static/object libraries that make up the GUI, and wires Qt-generated sources through either Qt 5 or Qt 6 wrappers. Later branches handle bundle metadata, install-time dependency deployment, Apple symlink creation, and Unix desktop integration.

## Dependencies
- Requires `CMakeLib`, `ManifestLib`, optional `CMakeVersion`, and Qt `Core/Widgets/Gui`.
- Consumes many top-level install path variables and optional features such as `CMake_INSTALL_DEPENDENCIES`, `USE_LGPL`, and `CMake_JOB_POOL_LINK_BIN`.

## Integration Points
This is the build integration hub for every file under `Source/QtDialog/`. It also determines which headers go through MOC and which `.ui` files generate code, making it the canonical build map for the GUI subsystem.

## Risks
The file combines build, packaging, and deployment logic, so seemingly small edits can break runtime packaging on only one platform. Qt 5/6 compatibility and manual plugin deployment paths are especially fragile.

## Test/Build Signals
Successful configuration with both Qt 5 and Qt 6 is the primary build signal. Packaging/install steps on Windows, macOS, and Linux are also critical because the file contains platform-specific deployment code rather than pure compilation logic.
