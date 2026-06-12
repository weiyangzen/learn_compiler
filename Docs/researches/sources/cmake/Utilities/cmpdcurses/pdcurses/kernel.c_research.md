# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/kernel.c

## Purpose
Manages saved terminal/screen modes, cursor visibility, ripped-off line registration, and sleep/update coordination. It is the state-transition layer between frontend curses mode and backend screen mode helpers.

## Important APIs/Data Structures
Main APIs are `def_prog_mode()`, `def_shell_mode()`, `reset_prog_mode()`, `reset_shell_mode()`, `savetty()`, `resetty()`, `curs_set()`, `napms()`, and `ripoffline()`. Important structures are the static `ctty` save slots holding copies of `SCREEN`, and the exported `linesripped`/`linesrippedoff` registration table.

## Control Flow
Mode-save calls copy the entire `SCREEN` structure and ask the backend to save matching mode state. Restore calls copy the saved `SCREEN` back, replay raw-output state if needed, restore backend mode, resize the screen if dimensions changed, and reapply cursor shape and position. `napms()` also doubles as a deferred palette redraw point: if `SP->dirty` is set, it temporarily hides cursor placement concerns, refreshes `curscr`, restores leave-ok/cursor visibility, then sleeps via `PDC_napms()` if requested. `ripoffline()` only records requests for later processing during `initscr()`.

## Dependencies
Relies on backend hooks `PDC_save_screen_mode()`, `PDC_restore_screen_mode()`, `PDC_reset_prog_mode()`, `PDC_reset_shell_mode()`, `PDC_curs_set()`, `PDC_gotoyx()`, and `PDC_napms()`. It also depends on `resize_term()`, `wrefresh()`, `leaveok()`, and `is_leaveok()`.

## Integration Points
Initialization (`initscr.c`) consumes the ripped-line registrations recorded here. Color changes from `color.c` set `SP->dirty`, which `napms()` resolves into an actual redraw. Endwin/refresh transitions rely on these saved modes to leave and re-enter curses cleanly.

## Risks
Saving and restoring the entire `SCREEN` structure is broad; any pointer fields copied back assume the pointed-to allocations remain valid. `napms()` doing redraw work is non-obvious and means “sleep” can have visible side effects after palette changes. `ripoffline()` only supports up to five entries and silently returns `ERR` beyond that.

## Test/Build Signals
Tests should verify save/restore across raw mode and resizing, cursor visibility round-trips, deferred redraw after `SP->dirty`, and correct ripoffline registration ordering for top and bottom lines. The file also contains compatibility aliases (`draino`, `fixterm`, `resetterm`, `saveterm`) that should map exactly to their modern counterparts.
