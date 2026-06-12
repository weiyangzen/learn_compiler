# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/initscr.c

## Purpose
Creates and tears down the top-level curses runtime state. It allocates `SP`, `stdscr`, `curscr`, `SP->lastscr`, initializes screen dimensions and mode flags, manages ripped-off lines and soft-label-key space, and handles screen resizing.

## Important APIs/Data Structures
Key APIs are `initscr()`, `endwin()`, `delscreen()`, `resize_term()`, `is_termresized()`, `curses_version()`, `PDC_get_version()`, and `set_tabsize()`. Important globals/state include `SP`, `stdscr`, `curscr`, `LINES`, `COLS`, `TABSIZE`, `ttytype`, `Mouse_status`, ripped-line globals, and the screen’s input/color tables.

## Control Flow
`initscr()` allocates `SCREEN`, opens the backend screen via `PDC_scr_open()`, initializes default mode flags, queries rows/columns, constructs the main windows, initializes soft-label keys and ripped-off lines, creates `stdscr`, clears it, allocates the color-pair table and input buffers, captures shell mode, fills terminal identity strings, and marks the screen alive. Shutdown is split between `endwin()` for temporary program/shell transitions and `delscreen()` for full resource release. `resize_term()` asks the backend to resize, updates global dimensions, resizes `curscr`, `stdscr`, `lastscr`, and the SLK window, then touches and queues redraws.

## Dependencies
This file is the frontend bridge to platform hooks like `PDC_scr_open()`, `PDC_scr_close()`, `PDC_scr_free()`, `PDC_get_rows()`, `PDC_get_columns()`, `PDC_resize_screen()`, and `PDC_get_cursor_mode()`. It also depends on window creation/resizing, SLK initialization, color-table setup, and mode-save helpers from other listed files.

## Integration Points
Nearly every other module depends on the globals initialized here. Input, refresh, color, mouse, SLK, and resize flows all consume fields seeded in `initscr()` and updated in `resize_term()`.

## Risks
Error handling is mixed: some failures return `NULL`, while others print to `stderr` and `exit()`, making this unsuitable for library consumers that expect recoverable initialization errors. `endwin()` assumes `SP` is valid and does not null-check before dereferencing. `resize_term()` intentionally does not process arbitrary user-created subwindows, so callers must repair their own window hierarchy after a resize.

## Test/Build Signals
Critical coverage areas are startup on small/invalid screens, preserve-screen mode, ripped-off line placement, SLK interaction with `LINES`, resource cleanup in `delscreen()`, and resize behavior for stdscr/curscr/SLK windows. `PDC_get_version()` also exposes build flags such as `PDC_WIDE`, `PDCDEBUG`, and `PDC_RGB`, making it a useful build-signal surface.
