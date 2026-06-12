# Research: sources/cmake/Modules/KDE3Macros.cmake

## Purpose
Legacy compatibility macro pack for KDE 3 projects that wires code generation, icon installation, automoc, and target creation into CMake build graphs.

## Important APIs/Data Structures
Defined entry points: macro `KDE3_ADD_DCOP_SKELS`, macro `KDE3_ADD_DCOP_STUBS`, macro `KDE3_ADD_KCFG_FILES`, macro `KDE3_ADD_MOC_FILES`, macro `KDE3_ADD_UI_FILES`, macro `KDE3_AUTOMOC`, macro `_KDE3_ADD_ICON_INSTALL_RULE`, macro `KDE3_INSTALL_ICONS`. Included modules: `AddFileDependencies`. Notable invoked helpers: `get_source_file_property`, `_KDE3_ADD_ICON_INSTALL_RULE`, `get_target_property`, `set_target_properties`, `kde3_install_libtool_file`. Key variables/properties: `HAVE_${_basename}_KIDL_RULE`, `HAVE_${_basename}_SKEL_RULE`, `HAVE_${_basename}_STUB_RULE`, `KDE3_BUILD_TESTS`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It extends the generated build graph with custom commands whose outputs become source dependencies or generated artifacts.

## Dependencies
Direct module dependencies: `AddFileDependencies`. External/runtime dependencies: `Qt/KDE3 code generators`, `KDE3 tool variables`.

## Integration Points
It integrates directly with project `CMakeLists.txt` files by adding custom commands, generated sources, object dependencies, install rules, and targets.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. This is legacy compatibility code around deprecated tooling and old macros, so modern generator or policy changes may expose fragile assumptions.

## Test/Build Signals
Generates build-time artifacts, so successful downstream compilation of generated sources is an important signal that the macros are wired correctly.
