# Research: sources/cmake/Modules/FindQt.cmake

## Purpose
`FindQt.cmake` is the deprecated dispatcher for projects that can use either Qt3 or Qt4. Its job is not to model Qt usage deeply, but to detect which major versions appear installed, force or infer `DESIRED_QT_VERSION`, and include `FindQt3.cmake` or `FindQt4.cmake`.

## Important APIs/data structures
- `QT3_INSTALLED`, `QT4_INSTALLED`, and `DESIRED_QT_VERSION` are the core state variables.
- `QT_QMAKE_EXECUTABLE_FINDQT`, `QT3_QGLOBAL_H_FILE`, and `QT4_QGLOBAL_H_FILE` are the main discovery probes.
- `Qt_FIND_VERSION` can narrow the major-version choice to `3` or `4`.

## Control flow
The module honors `_findqt_testing`, then uses `file(GLOB ...)` to look for common Qt3/Qt4 install layouts. It optionally refines detection through `qmake -query QT_VERSION` and header lookups for `qglobal.h`. If both major versions are present and no preference was set, it caches `DESIRED_QT_VERSION=0` to force a user decision. It then includes `FindQt3.cmake` or `FindQt4.cmake` and emits targeted error messages when neither version or the requested version is usable.

## Dependencies
- Delegates all detailed configuration to `FindQt3.cmake` or `FindQt4.cmake`.
- Uses `find_program`, `find_file`, and `execute_process`.
- Depends heavily on environment and filesystem conventions such as `QTDIR`, `QT_SEARCH_PATH`, and standard Unix/Windows install layouts.

## Integration points
- Entry point for legacy `find_package(Qt)` consumers that want dual Qt3/Qt4 compatibility.
- Propagates `Qt_FIND_REQUIRED` and `Qt_FIND_QUIETLY` into the selected version-specific module.
- Writes cache state for `DESIRED_QT_VERSION`, which can affect repeated configuration runs.

## Risks
- The dispatcher only supports major versions 3 and 4; any newer Qt installation must be handled elsewhere.
- It mixes heuristic filesystem scans with `qmake` and header detection, so stale installs or partial SDKs can produce ambiguous state.
- If both Qt versions exist, configuration becomes user-choice-sensitive and can fail until the cache is adjusted.

## Test/build signals
- Presence or absence of `qmake` and `qglobal.h` files are the main detection signals.
- `QT_FOUND` only becomes meaningful after the selected child module runs.
- `_findqt_testing` is a dedicated include-guard path for module-level tests.
