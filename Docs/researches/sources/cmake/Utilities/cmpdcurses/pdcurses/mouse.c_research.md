# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/mouse.c

## Purpose
Implements both the classic PDCurses mouse API and the ncurses-compatible mouse API layer on top of shared `SP->mouse_status` state. It manages event masks, coordinate translation, event unpacking into `MEVENT`, and one-slot mouse unget support.

## Important APIs/Data Structures
Key APIs are `mouse_set()`, `mouse_on()`, `mouse_off()`, `request_mouse_pos()`, `wmouse_position()`, `mousemask()`, `nc_getmouse()`, `ungetmouse()`, `wenclose()`, and `wmouse_trafo()`. Important state includes `SP->_trap_mbe`, `SP->mouse_status`, global `Mouse_status`, and the file-local `ungot` flag.

## Control Flow
Mask setters update `SP->_trap_mbe` and ask the backend to apply it through `PDC_mouse_set()`. Coordinate helpers either test enclosure or translate between screen-relative and window-relative coordinates. `mousemask()` stores the old mask, strips unsupported move events for ncurses compatibility, and delegates to `mouse_set()`. `nc_getmouse()` copies the latest status into an `MEVENT` by translating per-button change/action/modifier bits into ncurses `bstate` flags and then masks those flags through `SP->_trap_mbe`. `ungetmouse()` reverses that translation back into `SP->mouse_status` and pushes a synthetic `KEY_MOUSE`.

## Dependencies
Depends on backend hooks `PDC_mouse_set()` and `PDC_has_mouse()`, on `PDC_ungetch()` from `getch.c`, and on the shared button/mask constants from curses headers. It also assumes `stdscr` exists for `mouse_trafo()`.

## Integration Points
`getch.c` consumes this module by routing `KEY_MOUSE` through its filtering and SLK logic. Applications may mix classic and ncurses interfaces, and this file is the compatibility bridge between them.

## Risks
Only one mouse event can be pushed back because `ungetmouse()` is gated by a single boolean. `nc_getmouse()` contains `if (MOUSE_WHEEL_UP)` / `else if (MOUSE_WHEEL_DOWN)` checks that appear to use macros/constants rather than current-event state, so wheel translation correctness depends on those macro definitions expanding to status tests. The ncurses mask API intentionally drops move events, which may surprise code ported from the classic interface.

## Test/Build Signals
Tests should cover mask round-trips, coordinate transforms, modifier propagation, wheel events, and unget/reget behavior. Backend-enabled builds should confirm `has_mouse()` and `PDC_mouse_set()` wiring per platform.
