# Research: sources/cmake/Source/CursesDialog/cmCursesStringWidget.h

## Purpose
Declares the generic editable text widget used for string-like cache entries in the curses UI. It defines the edit-mode protocol that higher-level forms and path-oriented subclasses build on.

## Important APIs/Data Structures
Public APIs include `HandleInput(...)`, `SetString(...)`, `GetString()`, `GetValue()`, `SetInEdit(...)`, `GetInEdit()`, `OnTab(...)`, `OnReturn(...)`, `OnType(...)`, and `PrintKeys()`. Protected state `InEdit`, `OriginalString`, and `Done` controls the widget-local input loop.

## Control Flow
The class is designed around a modal editing cycle: non-edit mode waits for an activation key, then edit mode routes subsequent keys through overridable hooks until editing completes or is cancelled. Subclasses can specialize Tab, Return, or typing without reimplementing the full loop.

## Dependencies
Includes `cmCursesStandardIncludes.h` and `cmCursesWidget.h`, and forward-declares `cmCursesMainForm`. It therefore depends on both the shared widget abstraction and the parent form for certain callbacks.

## Integration Points
This widget is the primary editable base class in `CursesDialog`; `cmCursesPathWidget` extends it, and `cmCursesMainForm` treats its type tags specially during rerender. Toolbar updates also flow upward through the parent form passed into the handlers.

## Risks
The header reveals that edit state is retained inside the widget rather than centralized in the form, which increases coordination requirements during resize, page changes, and modal subforms. The hook surface is also broad enough that subclass overrides can easily violate base assumptions.

## Test/Build Signals
Compilation should validate the virtual interface across all derived widgets. Runtime coverage should focus on text editing transitions and subclass overrides that depend on this contract.
