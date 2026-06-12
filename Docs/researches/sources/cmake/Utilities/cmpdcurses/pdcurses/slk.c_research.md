# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/slk.c

## Purpose
Implements Soft Label Keys (SLKs): pre-initialization layout selection, label storage, display-window creation, attribute control, redraw, and mouse hit testing. It manages a separate curses window reserved at the bottom of the screen.

## Important APIs/Data Structures
Important APIs are `slk_init()`, `slk_set()`/`slk_wset()`, `slk_refresh()`, `slk_clear()`, `slk_restore()`, `slk_attrset()`, `slk_color()`, `PDC_slk_initialize()`, `PDC_slk_free()`, and `PDC_mouse_in_slk()`. State is held in file-local globals `slk`, `labels`, `label_fmt`, `label_length`, `label_line`, and `hidden`; each `SLK` stores `label`, `len`, `format`, and `start_col`.

## Control Flow
`slk_init()` must run before `initscr()` and chooses a layout format, number of labels, and allocates the label table. `PDC_slk_initialize()` is later called during screen setup or resize; it computes how many lines SLKs consume, creates `SP->slk_winptr` if needed, calculates label column positions with `_slk_calc()`, optionally draws an index line for ncurses format 3, and touches the SLK window. Label setters trim leading/trailing spaces, store aligned text and justification metadata, and redraw only the affected label via `_drawone()`. Refresh and attribute APIs act on `SP->slk_winptr` and often call `_redraw()` to repaint all labels with new styling.

## Dependencies
Depends on `newwin()`, `delwin()`, `touchwin()`, `wmove()`, `waddch()`, `whline()`, `mvwprintw()`, `wattrset()/wattron()/wattroff()`, `wcolor_set()`, `wnoutrefresh()`, and `doupdate()`. It also relies on `COLS`, `LINES`, and `SP->slk_winptr/slklines`.

## Integration Points
`initscr.c` and `resize_term()` call `PDC_slk_initialize()` and account for SLK lines by shrinking `LINES`. `getch.c` routes mouse clicks in the SLK area through `PDC_mouse_in_slk()` to synthesize function-key returns.

## Risks
This file is heavily stateful and pre-init sensitive: calling `slk_init()` after `SP` exists is rejected, and layout globals persist until `PDC_slk_free()`. Layout math is column-based and assumes the terminal is wide enough to host all labels; narrow screens may compress labels aggressively. Hidden-state redraw behavior depends on `_drawone()` being a no-op while hidden.

## Test/Build Signals
Tests should cover each supported layout, resize recalculation, label trimming/justification, attribute and color changes, hidden/restore behavior, and mouse hit detection mapping to label numbers. `PDC_WIDE` adds parallel wide-label APIs that should match narrow semantics.
