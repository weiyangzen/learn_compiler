# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/move.c

## Purpose
Provides logical cursor movement within windows and physical cursor movement on the terminal. It is a thin but foundational coordinate-validation layer.

## Important APIs/Data Structures
Public functions are `move()`, `wmove()`, and `mvcur()`. They operate on `stdscr`, arbitrary `WINDOW` objects, and global screen state `SP->cursrow/curscol`.

## Control Flow
`move()` and `wmove()` validate bounds against the target window dimensions and then simply assign `_curx/_cury`. `mvcur()` validates against global screen size, calls the backend `PDC_gotoyx()` for an immediate hardware move, and updates `SP->cursrow/curscol`.

## Dependencies
Depends on initialized globals `stdscr`, `SP`, `LINES`, `COLS`, and the backend cursor function `PDC_gotoyx()`. The logical moves are used throughout nearly every higher-level API in the subset.

## Integration Points
Many wrappers in other files delegate to `move()`/`wmove()` before performing their actual work. `mvcur()` and the logical cursor fields are ultimately consumed by `refresh.c` and backend display code to position the visible cursor.

## Risks
The file trusts current window dimensions entirely; if a resized or invalid window has inconsistent bounds, movement will allow or reject coordinates incorrectly. `mvcur()` mutates physical cursor state without touching any window cursor positions, so callers must understand the separation between logical and hardware cursors.

## Test/Build Signals
Basic bounds tests are sufficient here: valid and invalid moves on stdscr/windows, and `mvcur()` updating backend/global cursor position. Because many other modules depend on these helpers, failures here produce wide secondary fallout.
