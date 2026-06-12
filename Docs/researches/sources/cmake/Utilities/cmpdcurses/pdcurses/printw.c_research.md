# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/printw.c

## Purpose
Provides `printf`-style formatted output APIs for curses windows. It is a thin formatting wrapper that builds a temporary string and delegates actual rendering to `waddstr()`.

## Important APIs/Data Structures
The central function is `vwprintw()`, with wrappers `printw()`, `wprintw()`, `mvprintw()`, `mvwprintw()`, and the historical alias `vw_printw()`. The only internal data structure is a fixed 513-byte stack buffer.

## Control Flow
`vwprintw()` formats into `printbuf` using `vsnprintf()` when available or `vsprintf()` otherwise, then calls `waddstr()` and returns either `ERR` or the formatted length. The other functions optionally move the cursor first, then set up a `va_list` and delegate.

## Dependencies
Depends on `waddstr()` for actual output and on `move()`/`wmove()` for coordinate variants. Formatting behavior relies on C library varargs functions and the `HAVE_VSNPRINTF` build configuration.

## Integration Points
This is the idiomatic formatted-output API on top of the lower-level add-string/add-char routines. Any downstream rendering semantics, such as control-character translation or immediate refresh, are inherited from the underlying `waddstr()` path rather than handled here.

## Risks
The fixed-size temporary buffer means long formatted strings are truncated under `vsnprintf()` builds and potentially unsafe under fallback `vsprintf()` builds. The returned length is the formatter’s result, not necessarily the number of cells successfully rendered after truncation or rendering failure.

## Test/Build Signals
Tests should check truncation behavior around the 512-byte boundary, cursor movement wrappers, and consistency between `vwprintw()` and `vw_printw()`. Build flags determining `vsnprintf()` availability materially affect safety here.
