# Research: sources/cmake/Modules/Qt4Macros.cmake

## Purpose
- Provides the legacy Qt4 build macros that generate moc/uic/rcc/dbus/translation custom commands and attach the resulting files to targets.

## Important APIs/Data Structures
- Defined macros/functions: `macro(QT4_EXTRACT_OPTIONS)`, `macro(QT4_MAKE_OUTPUT_FILE)`, `macro(QT4_GET_MOC_FLAGS)`, `function(QT4_CREATE_MOC_COMMAND)`, `macro(QT4_GENERATE_MOC)`, `macro(QT4_WRAP_CPP)`, `macro(QT4_WRAP_UI)`, `macro(QT4_ADD_RESOURCES)`, ....
- Important variables touched: `${_qt4_files}`, `${_qt4_options}`, `_QT4_DOING_OPTIONS`, `_QT4_DOING_TARGET`, `${_qt4_target}`, `_checkinfile`, `rel`, `_outfile`.
- External tools or commands referenced: `Qt4::moc`, `Qt4::uic`, `Qt4::rcc`, `Qt4::qdbusxml2cpp`, `Qt4::qdbuscpp2xml`, `Qt4::lupdate`, `Qt4::lrelease`.

## Control Flow
- Most logic is packaged into legacy Qt4 macros. Callers first route arguments through `QT4_EXTRACT_OPTIONS`, then helper macros compute generated output paths and flags, and finally `add_custom_command(...)` rules are emitted for tools such as `moc`, `uic`, `rcc`, `qdbusxml2cpp`, `qdbuscpp2xml`, `lupdate`, and `lrelease`. Some macros also add source properties like `SKIP_AUTOMOC` and `OBJECT_DEPENDS`.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Runtime command dependencies inferred from the file: `Qt4::moc`, `Qt4::uic`, `Qt4::rcc`, `Qt4::qdbusxml2cpp`, `Qt4::qdbuscpp2xml`, `Qt4::lupdate`, `Qt4::lrelease`.

## Integration Points
- These Qt4 helpers are consumed by `FindQt4.cmake` and by downstream projects that still use the legacy Qt4 macro surface instead of modern imported targets and CMake automoc/autouic features.
- Notable state handoff variables: `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `WIN32`, `CMAKE_MATCH_1`, `CMAKE_MATCH_2`, `WIN`, `CMAKE_MINIMUM_REQUIRED_VERSION`, `CMAKE_AUTOMOC`, `CMAKE_FILES_DIRECTORY`, `QT_QT`, ....

## Risks
- This is legacy integration code with many custom-command entry points. Path quoting, generated-file dependency scanning, and interactions with modern automoc/autouic behavior are the main risk areas, especially on Windows and multi-config generators.

## Test/Build Signals
- The practical signal is whether generated Qt artifacts build and whether discovered Qt libraries link without missing transitive dependencies. The file itself emits no self-test beyond CMake configure success.
- Generated-file build rules created here are also observable in generator output, which is a useful signal when diagnosing missing Qt tool invocations.
