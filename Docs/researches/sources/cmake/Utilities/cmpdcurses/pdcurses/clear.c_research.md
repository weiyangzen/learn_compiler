# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/clear.c

## Purpose
Provides window-clearing operations: clear entire windows, clear to end of line, and clear to bottom. The implementation is centered on filling regions with the window background cell and marking affected lines dirty.

## Important APIs/Data Structures
Primary APIs are `wclrtoeol()`, `wclrtobot()`, `werase()`, and `wclear()`, plus stdscr wrappers. The key `WINDOW` fields are `_curx/_cury`, `_maxx/_maxy`, `_bkgd`, `_firstch/_lastch`, and `_clear`.

## Control Flow
`wclrtoeol()` fills the current row from cursor to right edge with `win->_bkgd`, adjusts the dirty span, and syncs. `wclrtobot()` saves the cursor, clears all rows below via repeated `wclrtoeol()`, restores the cursor, then clears the original line tail and syncs. `werase()` moves to `(0,0)` and delegates to `wclrtobot()`, while `wclear()` additionally sets `_clear` so the next refresh forces a full repaint.

## Dependencies
Relies on `wmove()` from the movement layer, `PDC_sync()` from window management, and shared `WINDOW` storage from `curspriv.h`. `stdscr` wrappers assume initialization has already produced a valid standard screen window.

## Integration Points
The `_clear` flag set here is consumed later by `refresh.c` to trigger a full-screen refresh path. The background semantics must stay consistent with insertion, deletion, and scroll code, which also use `_bkgd` as the canonical blank cell.

## Risks
`PDC_LOG()` prints cursor coordinates before the null-window check in `wclrtoeol()`, so a null call would dereference invalid state in debug builds. `wclrtobot()` does not honor scroll regions; the source even notes that ambiguity. Behavior depends on `_bkgd` containing both the fill character and the intended attributes.

## Test/Build Signals
Good regression targets are dirty-range updates after partial clears, `wclear()` full-refresh behavior, and preservation/restoration of the cursor during `wclrtobot()`. There are no local tests in the file, but the built-in man section clearly defines expected semantics.
