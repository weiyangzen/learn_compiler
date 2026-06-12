# Research: sources/cmake/Source/QtDialog/QCMakeWidgets.h

## Purpose
Declares shared custom widgets and helper functions for path editing, filesystem completion, and search filtering in `cmake-gui`.

## Important APIs/Data Structures
- `QCMakeFileEditor` base class with abstract `chooseFile()`, `fileDialogExists(bool)` signal, and embedded tool button state.
- `QCMakePathEditor` and `QCMakeFilePathEditor` specialize directory vs file selection.
- `QCMakeFileCompleter` overrides `pathFromIndex(...)`.
- `QCMakeComboBox` adds a `value` property for string cache entries with enumerated choices.
- Namespace `QtCMake` declares search-filter helper functions.

## Control Flow
The header defines a small widget toolkit reused by other dialogs and delegates. It hides UI-specific mechanics behind type-aware editors.

## Dependencies
- Includes Qt combo-box/completer/line-edit types and forward declarations for tool button and proxy model.

## Integration Points
Consumed by `AddCacheEntry`, `QCMakeCacheView`, `EnvironmentDialog`, `FirstConfigure`, and the main dialog path fields.

## Risks
Because these classes sit underneath many editors, subtle API changes can cascade across multiple dialogs and delegate code.

## Test/Build Signals
The header is MOC-processed and built into the GUI library. Compilation across Qt versions plus runtime editor instantiation are the main signals.
