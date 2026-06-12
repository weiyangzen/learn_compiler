# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/pad.c

## Purpose
Implements pads and subpads, which are window-like buffers larger than or independent from the visible screen. It provides pad creation and the refresh path that projects a selected pad region into `curscr`.

## Important APIs/Data Structures
Key APIs are `newpad()`, `subpad()`, `pnoutrefresh()`, `prefresh()`, `pechochar()`, and `is_pad()`. Important state includes window flags `_PAD`/`_SUBPAD`, pad cursor position, dirty markers, and the file-local saved coordinates used by `pechochar()`.

## Control Flow
`newpad()` allocates a regular window via `PDC_makenew()`/`PDC_makelines()`, erases it, marks it as `_PAD`, and seeds default saved viewport coordinates. `subpad()` validates that the requested region lies inside the parent pad, then constructs a child window sharing the parent row storage with `_SUBPAD`. `pnoutrefresh()` validates screen and pad coordinates, copies the requested rows/columns into `curscr`, updates `curscr` dirty spans, clears the pad’s dirty marks for copied lines, propagates `_clear`, and maps the pad cursor into `curscr` if the cursor falls inside the displayed viewport. `prefresh()` then calls `doupdate()`.

## Dependencies
Depends on window constructors from `window.c`, `doupdate()` from `refresh.c`, and `waddch()` for `pechochar()`. It also uses global `LINES`, `COLS`, and `curscr`.

## Integration Points
Pads are special-cased in `refresh.c` and `getch.c`, which reject direct `wrefresh()` and suppress auto-refresh-on-input behavior for pad windows. `pechochar()` is the convenience bridge between pad mutation and viewport refresh.

## Risks
`pechochar()` relies on file-local saved coordinates, but this file never updates them during `pnoutrefresh()` or `prefresh()`, so its “last-used viewport” behavior depends on state that is only initialized to defaults here. `pnoutrefresh()` copies directly into `curscr` with `memcpy()`, so incorrect bounds validation would corrupt the virtual screen.

## Test/Build Signals
Tests should verify viewport clipping, cursor mapping when the pad cursor is inside/outside the displayed region, subpad sharing semantics, and the special treatment of `_clear`. `pechochar()` is especially worth testing because the saved-viewport mechanism is easy to desynchronize.
