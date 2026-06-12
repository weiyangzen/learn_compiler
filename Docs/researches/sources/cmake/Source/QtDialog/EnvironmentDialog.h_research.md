# Research: sources/cmake/Source/QtDialog/EnvironmentDialog.h

## Purpose
Declares the environment editor dialog and the model/filter classes it uses.

## Important APIs/Data Structures
- `EnvironmentItemModel` extends `QStandardItemModel` with `environment()`, `clear()`, `appendVariable()`, `insertVariable()`, and `buddy(...)`.
- `EnvironmentSearchFilter` extends `QSortFilterProxyModel` and overrides `filterAcceptsRow(...)`.
- `EnvironmentDialog` exposes a constructor and `environment()` getter, with slots for add/remove/selection handling.

## Control Flow
The header defines a layered model-view design: raw environment state lives in the item model, filtering happens through a proxy, and the dialog owns both.

## Dependencies
- Includes Qt dialog/model/environment types and `ui_EnvironmentDialog.h`.

## Integration Points
Used by `CMakeSetupDialog` to edit the backend environment without exposing raw `QCMake` internals in the main window.

## Risks
Because the dialog returns a reconstructed `QProcessEnvironment`, callers must treat it as replace-all state rather than incremental patches.

## Test/Build Signals
This header is compiled and MOC-processed in the GUI build. Signal/slot compilation is the main build-time validation.
