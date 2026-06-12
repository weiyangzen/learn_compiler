# Research: sources/cmake/Source/CursesDialog/cmCursesBoolWidget.cxx

## Purpose
Implements the curses widget used for boolean cache entries in `ccmake`.

## Important APIs/Data Structures
- `cmCursesBoolWidget::HandleInput` is the interactive entry point used when the widget has focus.
- `SetValueAsBool` and `GetValueAsBool` translate between boolean semantics and the string state stored in the underlying curses field.
- The implementation also adjusts field colors and options so boolean values present differently from generic string widgets.

## Control Flow
- Construction creates the base widget with the supplied geometry.
- `HandleInput` responds to focus-time key events by toggling the boolean value and refreshing the window/field state.
- `SetValueAsBool` updates the displayed text and curses color pair so ON/OFF-style values are visually distinct.

## Dependencies
- Depends on the widget base class, curses field APIs, `cmCursesColor`, and `cmStateTypes` value semantics.

## Integration Points
- Used by `cmCursesCacheEntryComposite` whenever a cache entry has `cmStateEnums::BOOL` type.

## Risks
- UI correctness depends on matching displayed text, stored field value, and color state; if those drift, toggles become confusing.
- Key-handling behavior must stay consistent with the rest of the form navigation model.

## Test/Build Signals
- Signals are interactive: visible toggling, correct boolean serialization back into the cache entry, and stable curses refresh behavior.
