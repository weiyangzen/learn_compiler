# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/deleteln.c

## Purpose
Implements line insertion/deletion within a window by rearranging row pointers rather than copying cell-by-cell. It supports single-line delete/insert plus the generalized `winsdelln()` count-based API.

## Important APIs/Data Structures
Core routines are `wdeleteln()`, `winsertln()`, and `winsdelln()`. The implementation relies on `WINDOW` line-pointer array `_y`, scroll-region bound `_bmarg`, cursor row `_cury`, row dirty arrays, and background `_bkgd`.

## Control Flow
`wdeleteln()` saves the current row pointer, shifts row pointers upward from the cursor to the bottom margin, marks each moved row fully dirty, blanks the recycled bottom row, then reattaches that row at `_bmarg`. `winsertln()` performs the reverse from the bottom upward, recycling the last row buffer into the insertion point after blanking it. `winsdelln()` loops over `winsertln()` or `wdeleteln()` depending on the sign of `n`, and wrappers add optional `move()`/`wmove()`.

## Dependencies
Uses `move()` and `wmove()` wrappers from the movement layer but otherwise stays local to `WINDOW` storage management. It depends on the convention that blank lines are represented by `win->_bkgd` in every cell.

## Integration Points
These operations are part of scrolling/editing behavior and interact with any code that has cached row pointers into the window, since `_y` entries are reordered. Dirty ranges are set for `refresh.c` but `PDC_sync()` is notably not called here, leaving synchronization to callers.

## Risks
`wdeleteln()` only shifts within `_bmarg`, while `winsertln()` uses `win->_maxy - 1` rather than the bottom margin, so scroll-region semantics are asymmetric. The lack of an explicit `PDC_sync()` means immediate-refresh or sync-up behavior depends on caller layering. Any external pointer aliasing into `win->_y` rows becomes fragile because row identities are recycled.

## Test/Build Signals
Tests should cover full-window and restricted-margin behavior, repeated `winsdelln()` calls, and dirty marking after insert/delete. The pointer-swapping strategy is visible in the code and worth verifying under tools that catch stale row assumptions.
