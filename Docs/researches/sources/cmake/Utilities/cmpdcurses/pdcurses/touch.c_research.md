# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/touch.c

## Purpose
Manages dirty-mark bookkeeping for windows. It provides whole-window, line-range, and overlap-based ways to mark or clear change tracking without altering cell contents.

## Important APIs/Data Structures
Core APIs are `touchwin()`, `touchline()`, `untouchwin()`, `wtouchln()`, `is_linetouched()`, `is_wintouched()`, and `touchoverlap()`. The implementation operates on each window’s `_firstch`, `_lastch`, dimensions, and screen origin.

## Control Flow
The touch functions iterate over targeted rows and set dirty spans either to the full line (`0 .. _maxx-1`) or `_NO_CHANGE`. Query functions inspect whether any row or a specific row is marked changed. `touchoverlap()` computes the geometric overlap of two windows in screen coordinates, converts the overlap into `win2`-relative coordinates, and marks the overlapping rows in `win2` dirty.

## Dependencies
Depends on window geometry conventions and the `_NO_CHANGE` sentinel from `curspriv.h`. It has no direct refresh side effects; it only updates metadata consumed later by `refresh.c` and `panel.c`.

## Integration Points
Many files use these helpers to force redraws after structural operations: panel overlap maintenance, scrolling, resizing, initialization, and screen restore all rely on dirty-state manipulation. `is_wintouched()` also drives refresh decisions in `getch.c` and panel updates.

## Risks
The routines assume `_maxy` and `_maxx` are consistent and do not protect against corrupted window metadata. `touchoverlap()` overwrites `win2` dirty spans for overlapping rows instead of merging with existing wider spans, which is fine for full overlap marking but worth remembering.

## Test/Build Signals
Tests should cover full touch/untouch cycles, partial row ranges, overlap marking with and without intersection, and the query helpers. Since dirty metadata is central to rendering, failures here propagate widely.
