# Research: sources/cmake/Modules/FindQt3.cmake

## Purpose
`FindQt3.cmake` performs full Qt3 discovery: headers, libraries, tools, version parsing, platform-specific extras, and aggregate compatibility variables like `QT_LIBRARIES` and `QT_DEFINITIONS`.

## Important APIs/data structures
- Policy `CMP0159` is set `NEW` to support reliable regex capture updates from `file(STRINGS)`.
- Core cache/results: `QT_INCLUDE_DIR`, `QT_QT_LIBRARY`, `QT_QTMAIN_LIBRARY`, `QT_MOC_EXECUTABLE`, `QT_UIC_EXECUTABLE`, `Qt3_VERSION`, `QT_LIBRARIES`, and `QT_DEFINITIONS`.
- Compatibility booleans `QT_WRAP_CPP` and `QT_WRAP_UI` are derived from whether Qt3-compatible `moc` and `uic` are present.

## Control flow
The module first rejects coexistence with already-found Qt4. It searches common Qt3 include locations, validates that `qglobal.h` exists, and parses the Qt version string from that header. It then locates the main library, optional `qassistantclient`, `moc`, `uic`, and on Windows `qtmain`. After `find_package_handle_standard_args` confirms the core artifacts, it assembles platform-specific link lines, optionally appends X11, dynamic loader, or thread libraries, and finally validates that the discovered `moc` and `uic` actually report version 3 before setting `QT_WRAP_CPP` and `QT_WRAP_UI`.

## Dependencies
- Uses `find_path`, `find_library`, `find_program`, `file(STRINGS)`, and `execute_process`.
- Depends on `FindPackageHandleStandardArgs`.
- Optionally calls `find_package(X11)` and `find_package(Threads)`.
- Interacts with `FindQt.cmake` through `FPHSA_NAME_MISMATCHED` suppression.

## Integration points
- Downstream projects consume the legacy `QT_LIBRARIES`, `QT_INCLUDE_DIR`, and `QT_DEFINITIONS` variables directly.
- `QT_MT_REQUIRED` alters which library names are considered acceptable.
- The module is also the backend for `find_package(Qt)` when `DESIRED_QT_VERSION` resolves to `3`.

## Risks
- Qt3 and Qt4 are explicitly mutually exclusive in one project, so cached leftovers can break transitions.
- Tool lookup favors `QTDIR`, but plain `moc` or `uic` on `PATH` can still be misleading if version validation is bypassed conceptually by callers.
- The resulting link line is highly platform-conditional and encodes old assumptions about Qt2/Qt3 differences on Windows.

## Test/build signals
- `qglobal.h` parsing is the key version signal.
- `find_package_handle_standard_args(Qt3 REQUIRED_VARS QT_QT_LIBRARY QT_INCLUDE_DIR QT_MOC_EXECUTABLE VERSION_VAR Qt3_VERSION)` is the final found gate.
- `moc -v` and `uic -version` are used as build-tool validation signals before enabling the wrapper booleans.
