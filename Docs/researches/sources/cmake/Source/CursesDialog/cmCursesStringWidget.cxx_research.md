# Research: sources/cmake/Source/CursesDialog/cmCursesStringWidget.cxx

## Purpose
Implements the main editable text field behavior for curses cache entries. It manages enter/leave edit mode, text navigation, cancellation, and toolbar messaging for string-like values.

## Important APIs/Data Structures
State includes `InEdit`, `OriginalString`, and `Done`. Important methods are `HandleInput(...)`, `SetInEdit(...)`, `OnTab(...)`, `OnReturn(...)`, `OnType(...)`, `SetString(...)`, `GetString()`, `GetValue()`, and `PrintKeys()`.

## Control Flow
`HandleInput()` gates entry into edit mode on Enter or `i`, then runs a modal loop while the widget owns input. Inside the loop it toggles edit mode, delegates text insertion to `form_driver`, interprets movement and deletion keys, supports escape-based rollback to `OriginalString`, exits edit mode on navigation keys, and refreshes the screen after each step.

## Dependencies
Depends on `cmCursesColor`, `cmCursesForm`, `cmCursesMainForm`, the bundled form API, and `cmStateTypes.h`. It uses curses cursor visibility control via `curs_set()` and reads raw keys with `getch()`.

## Integration Points
This class is the base for path widgets and is used directly for ordinary string cache entries. The main form relies on its `PrintKeys()` override and on its string/path/filepath type tags to decide when to force widgets out of edit mode during rerendering.

## Risks
The code depends on curses field buffers and the wrapper’s `Value` string differently: `GetValue()` returns `field_buffer(...)` instead of `Value.c_str()`, so callers must tolerate trailing spaces and live field state. The modal input loop also duplicates some top-level navigation handling, making resize and edge-case interactions subtle.

## Test/Build Signals
Manual UI testing should verify entering edit mode, cursor movement, delete/backspace behavior, escape rollback, and leaving edit mode through both Enter and navigation keys. Build signals include successful linkage to the form driver request constants used throughout.
