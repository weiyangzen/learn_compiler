# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/getch.c

## Purpose
Provides the central keyboard and mouse input loop for PDCurses, including pushback, timeout handling, cooked-vs-raw buffering, echoing, clipboard shortcuts, selection highlighting, and wide-character wrappers. This is one of the most stateful modules in the subset.

## Important APIs/Data Structures
Key APIs are `wgetch()`, `PDC_ungetch()`, `flushinp()`, `PDC_get_key_modifiers()`, `PDC_return_key_modifiers()`, and `wget_wch()`. Important state includes `SP->c_ungch/c_ungind/c_ungmax`, cooked buffer indices `c_buffer/c_gindex/c_pindex`, mode flags like `raw_inp`, `cbreak`, `echo`, `delaytenths`, selection fields `sel_start/sel_end`, mouse state, and per-window flags like `_nodelay`, `_delayms`, `_use_keypad`, and `_leaveit`.

## Control Flow
`wgetch()` first refreshes non-pad windows if their visual state or cursor placement changed, then consumes ungotten characters, then optionally returns buffered cooked input. If no buffered data exists, it loops polling `PDC_check_key()`, applying timeout/nodelay policy via `napms(50)`, fetches events with `PDC_get_key()`, maps Shift-C/Shift-V to clipboard copy/paste, filters mouse events through `_mouse_key()`, rejects special keys when keypad is off, clears selection highlighting, translates carriage return, optionally echoes printable input with `waddch()`/`wrefresh()`, and either returns immediately in raw/cbreak mode or accumulates into the cooked line buffer until newline.

## Dependencies
Relies heavily on backend hooks: `PDC_check_key()`, `PDC_get_key()`, `PDC_flushinp()`, clipboard functions, and `PDC_modifiers_set()`. It also depends on refresh, mouse, SLK, and output routines (`wrefresh()`, `waddch()`, `PDC_mouse_in_slk()`, `napms()`).

## Integration Points
This is the convergence point for window refresh, mouse translation, selection/copy-paste behavior, and mode flags configured by `inopts.c`. The clipboard path integrates with `wincon/pdcclip.c` on Windows backends. Wide-character input wrappers preserve the same core logic and only adjust return conventions.

## Risks
The function multiplexes many concerns, so subtle flag interactions are likely: keypad filtering, timeout modes, echo, cooked buffering, and selection state all cross. `_paste()` reallocates the unget stack in-place and returns `-1` on allocation failure, which the main loop treats as an unwanted key and silently retries. Mouse selection math uses global `COLS` and `curscr`, so resizing or stale dimensions could skew selection copying.

## Test/Build Signals
High-value tests include timeout behavior (`halfdelay`, `wtimeout`, `nodelay`), keypad on/off filtering, cooked input line buffering, echo suppression, mouse-to-`KEY_F(n)` translation for SLKs, and clipboard paste into the unget stack. `PDC_WIDE` changes API return contracts and should be exercised separately.
