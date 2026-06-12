# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/refresh.c

## Purpose
Implements the core two-stage refresh pipeline: copying changed window content into the virtual screen (`curscr`) and then diffing that virtual screen against the last physical image (`SP->lastscr`) to drive backend updates. This is the main rendering coordinator.

## Important APIs/Data Structures
Key functions are `wnoutrefresh()`, `doupdate()`, `wrefresh()`, `refresh()`, `wredrawln()`, and `redrawwin()`. Critical data includes each window’s `_firstch/_lastch`, `_y`, `_clear`, `_leaveit`, `curscr`, `SP->lastscr`, and global screen dimensions/state in `SP`.

## Control Flow
`wnoutrefresh()` rejects pads, then for each changed row in the source window compares the claimed dirty range against the current `curscr` row, trims unchanged edges, copies only real differences into `curscr`, expands `curscr` dirty spans, clears the source dirty marks, and maps the source cursor into `curscr` if leave-ok is off. `doupdate()` handles the special case of returning from `endwin()`, chooses whether to clear the full screen, walks every screen row, computes runs of changed cells versus `SP->lastscr`, passes those runs to `PDC_transform_line()`, copies the changed cells into `SP->lastscr`, clears virtual dirty marks, restores cursor placement if visible, and calls `PDC_doupdate()`. `wrefresh()` is the convenience wrapper combining both stages.

## Dependencies
Depends on `isendwin()`/`reset_prog_mode()` from `initscr.c` and `kernel.c`, on backend hooks `PDC_transform_line()`, `PDC_gotoyx()`, and `PDC_doupdate()`, and on dirty tracking established by nearly every other module in the subset.

## Integration Points
All window mutation code ultimately flows into this refresh pipeline by setting dirty spans and optionally `_clear`. Backend files like `wincon/pdcdisp.c` consume the line packets emitted through `PDC_transform_line()`.

## Risks
The efficiency and correctness of the entire UI depend on dirty-span accuracy; over-marking wastes work, under-marking causes stale display. `wnoutrefresh()` rejects pads outright, so callers must go through `pad.c`. The run-merging heuristic in `doupdate()` intentionally bridges single unchanged cells between changes, which is efficient for output batching but can complicate reasoning about exact backend writes.

## Test/Build Signals
Critical tests include partial-row updates, full-screen clears, returning from `endwin()`, leave-ok cursor behavior, and correct handling of windows that fully cover the screen. Backend-specific tests should assert that `PDC_transform_line()` receives the expected runs for representative dirty patterns.
