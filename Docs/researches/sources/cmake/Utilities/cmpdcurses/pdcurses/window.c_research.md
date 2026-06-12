# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/window.c

## Purpose
Implements creation, destruction, duplication, movement, resizing, parent/child window relationships, and post-mutation synchronization behavior for `WINDOW` objects. This file defines the core memory model for curses windows in the subset.

## Important APIs/Data Structures
Key APIs are `newwin()`, `subwin()`, `derwin()`, `dupwin()`, `delwin()`, `mvwin()`, `mvderwin()`, `resize_window()`, `wresize()`, `syncok()`, `wsyncup()`, `wcursyncup()`, `wsyncdown()`, `PDC_makenew()`, `PDC_makelines()`, and `PDC_sync()`. The central structure is `WINDOW`, especially `_y`, `_firstch`, `_lastch`, geometry fields, parent pointers, behavior flags, and background/attribute state.

## Control Flow
`PDC_makenew()` allocates the `WINDOW` shell plus row-pointer and dirty arrays, seeds geometry, defaults, and full dirty state. `PDC_makelines()` then allocates each row buffer for non-subwindows. `newwin()` resolves zero dimensions against `LINES/COLS`, validates screen fit, allocates the window, and erases it. `subwin()`/`derwin()` create child windows that share parent row storage and copy key behavioral flags. `resize_window()` builds a replacement window or subwindow, copies or shares content as appropriate, preserves as much cursor/margin state as possible, frees the old arrays, then overwrites the original struct with the new one. `PDC_sync()` triggers `wrefresh()` and/or `wsyncup()` depending on `_immed` and `_sync`.

## Dependencies
Depends on `touchwin()` from `touch.c`, `werase()` from `clear.c`, `copywin()` from `overlay.c`, `wrefresh()` from `refresh.c`, and multiple global screen values from `initscr.c`. Memory allocation and pointer ownership are handled directly here.

## Integration Points
Every other window-manipulating module depends on these constructors and invariants. Resize flows from `initscr.c`, pad/subpad creation from `pad.c`, and panel movement from `panel.c` all build on this implementation.

## Risks
Memory ownership is subtle: subwindows share row storage while owning their own pointer arrays and dirty arrays, so deletion order matters. `resize_window()` does not recursively update child subwindows, matching the source comment but leaving callers to repair dependent windows themselves. The function overwrites the original `WINDOW` struct in place with `*win = *new`, so any external cached pointers to old arrays or assumptions about identity become invalid immediately.

## Test/Build Signals
Critical tests include full-window creation, subwindow aliasing, `dupwin()` state preservation, `mvderwin()` remapping inside parents, resize content preservation, and `syncok()` effects through `PDC_sync()`. Because this file defines the storage model, memory-safety tooling is especially valuable here.
