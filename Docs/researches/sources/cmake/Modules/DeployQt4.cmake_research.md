# Research: sources/cmake/Modules/DeployQt4.cmake

## Purpose
This deprecated helper module automates deployment of standalone Qt4 executables. It handles plugin installation or copying, optional `qt.conf` generation, and post-processing through `BundleUtilities` so installed applications can run away from the original build machine.

## Important APIs/Data Structures
Public functions are `write_qt4_conf`, `resolve_qt4_paths`, `fixup_qt4_executable`, `install_qt4_plugin_path`, `install_qt4_plugin`, and `install_qt4_executable`. Important state includes `DeployQt4_apple_plugins_dir`, Qt-derived variables like `QT_LIBRARY_DIR`, `QT_BINARY_DIR`, `QT_QTCORE_LIBRARY_RELEASE`, `QT_IS_STATIC`, and the generated install-time `install(CODE ...)` snippet that re-includes this module.

## Control Flow
The module starts by defining small helper functions for writing `qt.conf` and normalizing possibly relative library paths. If policy/environment allow `BundleUtilities`, it defines `fixup_qt4_executable`, which inspects arguments, chooses bundle layout based on `APPLE`, collects plugin paths, validates libraries, optionally writes `qt.conf`, and calls `fixup_bundle`. `install_qt4_plugin_path` computes the destination plugin directory, optionally copying immediately or generating install rules. `install_qt4_plugin` resolves plugin names through `QT_<NAME>_PLUGIN_{RELEASE,DEBUG}` variables and handles multi-config generators. `install_qt4_executable` orchestrates plugin installation, library path normalization, and emits install-time CMake code that reruns `fixup_qt4_executable` in the staged install tree.

## Dependencies
The main dependency is `BundleUtilities.cmake`, guarded by `CMP0080`. The module also relies heavily on Qt4 discovery variables being pre-populated elsewhere. It uses built-in install/file/property commands and the helper `gp_file_type` from `BundleUtilities`.

## Integration Points
Projects include this module after locating Qt4 and call its functions from install logic. The strongest integration point is the generated `install(CODE ...)` block, which re-enters the module during installation rather than only at configure time.

## Risks
The module targets Qt4 specifically and is deprecated, so it bakes in legacy assumptions about plugin variables and application layout. Multi-config handling is complex and conditional, especially around debug/release plugin resolution. The install-time code path means failures can occur late, during `cmake --install`, rather than during configuration. Static Qt builds skip plugin installation entirely.

## Test/Build Signals
Expected signals are status messages like `Writing .../qt.conf` or `fixup_qt4_executable`, generated plugin install rules under bundle or executable-relative plugin directories, and an install step that runs `fixup_bundle` with resolved library and plugin paths. Warnings about unrecognized Qt plugins or static Qt are explicit compatibility signals.
