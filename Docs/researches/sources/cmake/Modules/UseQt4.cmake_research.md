# Research: sources/cmake/Modules/UseQt4.cmake

## Purpose
Applies legacy directory-scope usage requirements for Qt 4 after `FindQt` has populated Qt-related variables.

## Important APIs/Data Structures
- Directory-scope mutation APIs: `add_definitions`, `include_directories`, `set_property(DIRECTORY APPEND PROPERTY COMPILE_DEFINITIONS ...)`.
- Accumulator variables: `QT_LIBRARIES`, `QT_LIBRARIES_PLUGINS`.
- Module dependency tables such as `QT_QT3SUPPORT_MODULE_DEPENDS`, `QT_QTWEBKIT_MODULE_DEPENDS`.
- Per-module gates: `QT_USE_<module>`, `QT_<module>_FOUND`, `QT_<module>_LIBRARY`, `QT_<module>_PLUGINS`.

## Control Flow
- Applies base Qt definitions and include directories, respecting `QT_INCLUDE_DIRS_NO_SYSTEM`.
- Initializes `QT_LIBRARIES` and optionally prepends `QT_QTMAIN_LIBRARY` for Windows GUI apps.
- Resolves whether `QTCORE` and `QTGUI` should be enabled by default unless explicitly suppressed.
- Seeds a dependency graph between Qt modules.
- Iterates modules in dependency order; for each requested or dependency-induced module:
  - emits compile definitions like `-DQT_GUI_LIB`,
  - adds module include directories,
  - appends module libraries and plugin libraries,
  - appends transitive module dependencies for later passes.
- Emits a message if a requested module is not found.

## Dependencies
- Expects `FindQt`/Qt4 variables to already exist.
- Uses directory-level compile and include mutation rather than target properties.

## Integration Points
- Older `CMakeLists.txt` files include this module after configuring `QT_USE_*` switches.
- Downstream targets then link against `QT_LIBRARIES` and optionally `QT_LIBRARIES_PLUGINS`.

## Risks
- Global directory-side effects leak to every target in scope.
- Ordering matters because dependency-induced `QT_USE_<module>_DEPENDS` flags are accumulated during the loop.
- The module assumes a Qt4-era variable contract and does not model usage requirements as imported targets.

## Test/Build Signals
- Missing module messages are the main configure-time signal.
- Successful integration is reflected in populated `QT_LIBRARIES`, compile definitions, and include paths.
