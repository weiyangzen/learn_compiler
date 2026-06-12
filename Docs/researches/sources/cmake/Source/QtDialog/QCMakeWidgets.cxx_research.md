# Research: sources/cmake/Source/QtDialog/QCMakeWidgets.cxx

## Purpose
Implements shared custom Qt widgets used across `cmake-gui`, mainly file/path editors, filesystem completers, and search-filter helpers.

## Important APIs/Data Structures
- `QCMakeFileEditor` adds an embedded `...` tool button and emits `fileDialogExists(bool)`.
- `QCMakePathEditor` and `QCMakeFilePathEditor` open directory and file dialogs respectively.
- `QCMakeFileCompleter` wraps filesystem models and normalizes returned paths.
- Namespace `QtCMake` provides `setSearchFilter(...)` and `setSearchFilterColor(...)`.

## Control Flow
Base editor construction installs the tool button and click handler. `resizeEvent()` reserves space for the button inside the line edit. Specialized editors open modal file dialogs and normalize chosen paths. Static helpers reuse one filesystem model instance per completer mode. Search filtering either validates a `QRegularExpression` on newer Qt or falls back to fixed-string matching on older Qt, with invalid regexes coloring the search box red.

## Dependencies
- Uses many Qt widget/model classes and version-gated filesystem model APIs.

## Integration Points
Used by cache editors, the add-cache-entry dialog, binary/source directory controls, and the environment dialog’s filtering UI.

## Risks
Widget behavior varies by Qt version, especially filesystem model choice and regex filtering. The file-dialog flag signal is also relied on by the cache delegate to avoid a historical focus-related crash.

## Test/Build Signals
Built into `CMakeGUILib`. Useful checks include path normalization, completer behavior on Qt 5 vs 6, invalid search regex handling, and the file-dialog focus workaround.
