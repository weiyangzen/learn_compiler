# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/scroll.c

## Purpose
Implements vertical scrolling within a window by rotating row pointers inside the active scroll region and blanking recycled rows. It provides one-line and N-line scroll interfaces.

## Important APIs/Data Structures
Core routine is `wscrl()`, with wrappers `scrl()` and `scroll()`. It uses `WINDOW` scroll flags and margins (`_scroll`, `_tmarg`, `_bmarg`), row storage `_y`, background `_bkgd`, and dirty marking via `touchline()`.

## Control Flow
`wscrl()` rejects null windows, disabled scrolling, and zero-line requests. Depending on the sign of `n`, it sets start/end indices and direction, then repeats pointer rotation for each requested line: save the boundary row pointer, shift row pointers through the region, attach the saved row at the opposite end, blank every cell in that recycled row with `_bkgd`, mark the full scroll region touched, and call `PDC_sync()`.

## Dependencies
Depends on `touchline()` from `touch.c` and `PDC_sync()` from `window.c`. It assumes scroll-region margins were configured elsewhere, usually via `wsetscrreg()` in `outopts.c`.

## Integration Points
This routine is used implicitly by higher-level add/delete operations when a window with scrolling enabled moves off its bottom margin. Refresh later consumes the touched scroll region as a full redraw.

## Risks
The source comment says scrolling is valid for window and pad, but the manpage says pads are not allowed; the implementation only checks `_scroll`, so pad behavior depends on how callers configure pad flags. Scrolling by large `n` repeats pointer rotation one line at a time, which is simple but not optimized.

## Test/Build Signals
Tests should cover positive and negative scroll counts, non-default scroll margins, background fill in recycled rows, and interaction with `_scroll` disabled. Documentation-versus-code behavior for pads is worth clarifying in regression tests.
