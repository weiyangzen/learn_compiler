# Research: sources/cmake/Source/CursesDialog/form/frm_data.c

## Purpose
Implements visibility checks for off-screen data before and after the current viewport in the active field.

## Important APIs/Data Structures
The public APIs are `data_behind(const FORM*)` and `data_ahead(const FORM*)`. A private helper `After_Last_Non_Pad_Position(...)` trims trailing pad characters while scanning captured window text.

## Control Flow
`data_behind(...)` checks the current field and reports whether vertical `toprow` or horizontal `begincol` scrolling has already moved away from the field origin. `data_ahead(...)` scans screen content beyond the visible region using `wmove` and `winnstr`, looking for any non-pad content in later columns or rows, then restores the cursor if it moved.

## Dependencies
Depends on `form.priv.h`, curses window I/O, `Single_Line_Field`, and the field pad character. It reads the current field window `form->w`, which must already be prepared by posting/driver logic elsewhere.

## Integration Points
These APIs are part of the public form contract and useful for UI code that wants scroll indicators. The listed C++ layer does not call them directly, but the logic is relevant for long-message and dynamic-field behavior that relies on the same scrolling state.

## Risks
`data_ahead(...)` infers content by reading rendered window text rather than scanning raw buffers, so correctness depends on display synchronization. Large single-line fields allocate a temporary buffer dynamically, introducing a small heap-allocation path in a query routine.

## Test/Build Signals
Runtime tests should cover horizontally and vertically scrollable fields with custom pad characters. Successful scrolling behavior in long or dynamic fields is a useful indirect signal.
