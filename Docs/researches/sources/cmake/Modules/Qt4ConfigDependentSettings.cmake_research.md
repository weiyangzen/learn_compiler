# Research: sources/cmake/Modules/Qt4ConfigDependentSettings.cmake

## Purpose
- Computes secondary library dependencies for Qt4 modules, especially when linking against a static Qt build that requires explicit transitive system libraries.

## Important APIs/Data Structures
- Important variables touched: `QT_QTGUI_LIB_DEPENDENCIES`, `QT_QTCORE_LIB_DEPENDENCIES`, `QT_QTNETWORK_LIB_DEPENDENCIES`, `QT_QTOPENGL_LIB_DEPENDENCIES`, `QT_QTDBUS_LIB_DEPENDENCIES`, `QT_QTHELP_LIB_DEPENDENCIES`, `QT_IS_STATIC`, `QT_DEFINITIONS`.

## Control Flow
- The script first decides whether the discovered Qt is static or shared. Shared builds return early after possibly appending `-DQT_DLL`; static builds continue through a series of feature gates (`system-png`, `xrender`, `openssl-linked`, `dbus`, `glib`, etc.) and append dependency libraries only when the relevant Qt configuration token and host libraries are present.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Package lookups: `OpenGL`, `PNG`, `JPEG`, `TIFF`, `X11`, `Freetype`, `ZLIB`, `OpenSSL`, `Threads`.
- Library probes: `MNG_LIBRARY`, `QT_FONTCONFIG_LIBRARY`, `QT_DBUS_LIBRARY`, `QT_GLIB_LIBRARY`, `QT_GTHREAD_LIBRARY`, `QT_GOBJECT_LIBRARY`, `QT_RT_LIBRARY`.

## Integration Points
- These Qt4 helpers are consumed by `FindQt4.cmake` and by downstream projects that still use the legacy Qt4 macro surface instead of modern imported targets and CMake automoc/autouic features.
- Notable state handoff variables: `QT_QTGUI_LIB_DEPENDENCIES`, `QT_QTCORE_LIB_DEPENDENCIES`, `QT_QTNETWORK_LIB_DEPENDENCIES`, `QT_QTOPENGL_LIB_DEPENDENCIES`, `QT_QTDBUS_LIB_DEPENDENCIES`, `QT_QTHELP_LIB_DEPENDENCIES`, `QT_QTCLUCENE_LIBRARY`, `WIN`, `QT_CONFIG`, `QT_IS_STATIC`, ....

## Risks
- Qt4 and many of its dependency patterns are legacy. Static/shared detection by file suffix or qconfig token can miss unusual packaging layouts, and the module can silently omit transitive libraries if `find_package`/`find_library` results are incomplete.

## Test/Build Signals
- The practical signal is whether generated Qt artifacts build and whether discovered Qt libraries link without missing transitive dependencies. The file itself emits no self-test beyond CMake configure success.
