# Research: sources/cmake/Modules/FindQt4.cmake

## Purpose
`FindQt4.cmake` is the full legacy integration layer for Qt4. It discovers the Qt installation through `qmake`, interrogates installation directories, locates module libraries and tools, constructs imported targets, defines compatibility variables, exposes plugin metadata, and includes the macro layer used to generate Qt build artifacts.

## Important APIs/data structures
- Component flags `QT_USE_<COMPONENT>` and `QT_DONT_USE_QTCORE/QT_DONT_USE_QTGUI` model requested modules.
- `_QT4_QUERY_QMAKE`, `_QT4_GET_VERSION_COMPONENTS`, and `_QT4_FIND_QMAKE` are the core helper functions for deriving install metadata.
- `_QT4_ADJUST_LIB_VARS` is the central macro for normalizing debug/release libraries and creating `Qt4::<Module>` imported targets.
- State variables such as `QT_QMAKE_EXECUTABLE`, `QTVERSION`, `QT_LIBRARY_DIR`, `QT_HEADERS_DIR`, `QT_MKSPECS_DIR`, `QT_BINARY_DIR`, and `QT_MODULES` drive most downstream discovery.
- Imported tool targets like `Qt4::moc`, `Qt4::uic`, `Qt4::rcc`, and `Qt4::qmake` are created alongside module targets.

## Control flow
The module begins by mapping `Qt4_FIND_COMPONENTS` onto internal usage flags and rejecting coexistence with an already-found Qt3. It then locates a Qt4-capable `qmake`, queries version and install paths, reads `qconfig.pri` for configuration details such as `QT_LIBINFIX`, and resolves `QtCore` as the anchor for the rest of the installation. From there it discovers headers, module include directories, debug/release libraries, platform extras like `qtmain`, window-system symbols, Qt tools, plugin directories, and plugin binaries. `_QT4_ADJUST_LIB_VARS` converts raw paths into compatibility variables and imported targets, then the module attaches inter-target public/private dependencies, includes `Qt4ConfigDependentSettings.cmake` and `Qt4Macros.cmake`, computes required-variable sets from requested components, and finalizes via `find_package_handle_standard_args`.

## Dependencies
- Includes `CheckCXXSymbolExists.cmake`, `FindPackageHandleStandardArgs`, `CMakePushCheckState.cmake`, `MacroAddFileDependencies.cmake`, `Qt4ConfigDependentSettings.cmake`, and `Qt4Macros.cmake`.
- Relies on `qmake -query` and filesystem layout reported by the Qt installation.
- Uses `find_library`, `find_path`, `find_program`, `file(READ)`, `execute_process`, and window-system symbol checks.
- On Windows, it encodes specific handling for `qtmain` and ActiveQt modules.

## Integration points
- Main downstream surface is the `Qt4::<Module>` imported target set.
- Legacy integrations still consume `QT_*` library/include variables and `QT_USE_FILE`.
- Tool targets and included macros support code generation workflows for `moc`, `uic`, `rcc`, D-Bus helpers, and translation tooling.
- Plugin directory variables and discovered plugin binaries can be consumed by deployment logic.

## Risks
- This is a very stateful module with many cache variables; changing `qmake` or switching Qt installations mid-build can leave stale cache data behind.
- Imported-target wiring is extensive and platform-sensitive, so subtle dependency bugs can appear when a partial Qt installation is present.
- The module assumes Qt4-era naming, directory structures, and plugin inventories; modern toolchains may expose edge cases it does not expect.
- It explicitly blocks mixed Qt3/Qt4 usage and can also conflict conceptually with Qt5/Qt6 assumptions in a single build tree.

## Test/build signals
- The strongest signals come from `qmake -query`, `qconfig.pri` parsing, and successful `QtCore` resolution.
- Window-system symbol probes against `QtCore/qglobal.h` provide platform configuration signals.
- Found tool executables (`moc`, `uic`, `rcc`, D-Bus helpers, translation tools) are build-readiness signals beyond basic package detection.
- `find_package_handle_standard_args(Qt4 ...)` uses a component-sensitive required-variable set, so missing requested modules fail configuration explicitly.
