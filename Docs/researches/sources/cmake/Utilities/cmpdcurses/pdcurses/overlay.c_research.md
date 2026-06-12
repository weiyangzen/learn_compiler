# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/overlay.c

## Purpose
Copies cell regions between windows, either destructively or while skipping blanks. It provides overlap-aware whole-window copies and region-based `copywin()`.

## Important APIs/Data Structures
Primary APIs are `overlay()`, `overwrite()`, and `copywin()`. Internally, `_copy_win()` and `_copy_overlap()` work directly with source/destination `WINDOW` cell arrays and destination dirty-span arrays.

## Control Flow
`overlay()` and `overwrite()` compute the physical overlap rectangle between source and destination windows, convert that back into per-window offsets, and call `_copy_win()`. `_copy_win()` walks the requested rows and columns, compares source and destination cells, optionally skips source blanks in overlay mode, writes changed cells into the destination, and updates per-line dirty ranges. `copywin()` bypasses overlap detection by using caller-specified source/destination rectangles after validating bounds.

## Dependencies
Depends on `WINDOW` geometry conventions and dirty-range semantics from the refresh system. It avoids any direct refresh calls, leaving redraw to later refresh operations.

## Integration Points
`scr_dump.c` uses `overwrite()` to restore screen snapshots, and `resize_window()` in `window.c` uses `copywin()` to preserve content across reallocation. Any caller that composites windows without the panel library can use these routines.

## Risks
Destination `curscr` is explicitly rejected by `copywin()`, but `overlay()`/`overwrite()` only null-check windows and otherwise permit direct writes, so callers must choose APIs carefully. The overlap math uses half-open bounds and assumes `_begx/_begy` plus `_maxx/_maxy` describe valid rectangles; off-by-one mistakes in surrounding code would surface here.

## Test/Build Signals
Good tests cover non-overlapping no-op cases, blank-skipping overlay semantics, exact dirty-range updates, and bounded region copying in `copywin()`. Because the file does not refresh, tests should inspect destination buffers or dirty markers directly.
