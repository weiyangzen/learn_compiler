# Research: sources/cmake/Source/CursesDialog/cmCursesPathWidget.cxx

## Purpose
Implements editable path entry behavior on top of the generic string widget, adding path-specific coloring and tab completion over filesystem matches.

## Important APIs/Data Structures
The class uses inherited edit-mode state plus `LastString`, `LastGlob`, `Cycle`, and `CurrentIndex` to manage repeated completion cycling. It overrides `OnType(...)`, `OnTab(...)`, and `OnReturn(...)`.

## Control Flow
Normal typing resets completion state and falls back to `cmCursesStringWidget::OnType`. Pressing Tab flushes the current field buffer via `REQ_NEXT_FIELD`/`REQ_PREV_FIELD`, trims trailing whitespace, builds a glob, calls `cmSystemTools::SimpleGlob`, writes the selected match back to the field, and advances the cycling index for repeated tabs.

## Dependencies
Depends on `cmCursesColor`, `cmCursesMainForm`, the base string widget, `cmStateTypes.h`, and `cmSystemTools` for globbing and directory checks. It also uses form driver requests directly to keep curses buffers synchronized.

## Integration Points
`cmCursesFilePathWidget` reuses this implementation and changes behavior only through the `Type` tag. The main form treats it as a string-like editor, while path completion depends on the low-level `FORM*` obtained from the parent form.

## Risks
`OnTab()` assumes `GetString()` returns a non-empty buffer and indexes `cstr[cstr.size() - 1]`, so empty-string edge cases are delicate. Completion also depends on immediate synchronization between curses field buffers and the wrapper string state, which is why the code uses form-driver “tricks” before reading.

## Test/Build Signals
Manual testing should cover directory completion, cycling across repeated Tab presses, and behavior after arbitrary typing resets the cycle. Build success is important but insufficient because most correctness lives in interactive terminal behavior and filesystem state.
