# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/delch.c

## Purpose
Handles deletion of a single character at the cursor within a window. The operation shifts the remaining line contents left and fills the vacated tail cell with the window background.

## Important APIs/Data Structures
Main API is `wdelch()` with stdscr and move-and-delete wrappers. It directly manipulates `WINDOW` row storage `_y[y]`, dirty markers `_firstch/_lastch`, cursor fields, and background `_bkgd`.

## Control Flow
`wdelch()` validates the window, computes the current row and column, uses `memmove()` to shift the tail portion of the row one cell left, writes `_bkgd` into the last column, widens the dirty span to include the deletion point through line end, and calls `PDC_sync()`. The wrapper APIs only resolve `stdscr` and optional movement first.

## Dependencies
Depends on `move()`, `wmove()`, and `PDC_sync()`, plus `string.h` for `memmove()`. It assumes window geometry and cursor coordinates are already valid.

## Integration Points
This function is one of the basic text-editing primitives used by higher-level input or line-editing code. The dirty-range updates feed directly into the refresh subsystem.

## Risks
The implementation trusts that `_curx/_cury` are within bounds; if upstream code corrupts them, `memmove()` will operate on invalid memory. Only the current row is updated, so callers expecting scrolling or multiline deletion behavior must compose that elsewhere.

## Test/Build Signals
Tests should verify left-shift behavior at middle and right-edge positions, preservation of cursor location, correct background fill in the last column, and proper dirty span updates. The manpage block documents the intended no-cursor-move semantics.
