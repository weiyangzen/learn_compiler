# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/outopts.c

## Purpose
Implements output-side option setters such as clear-on-refresh, leave-ok, scroll regions, immediate refresh, and raw output. This file configures how later mutations and refreshes behave rather than drawing anything itself.

## Important APIs/Data Structures
Main functions are `clearok()`, `immedok()`, `leaveok()`, `wsetscrreg()`, `scrollok()`, `raw_output()`, and `is_leaveok()`. State lives in `WINDOW` flags `_clear`, `_immed`, `_leaveit`, `_tmarg`, `_bmarg`, `_scroll`, and `SP->raw_out`.

## Control Flow
Most APIs are straightforward setters with null checks. `leaveok()` additionally calls `curs_set(!bf)` to hide or show the cursor according to leave-ok mode. `wsetscrreg()` validates that the current cursor lies inside the requested region before updating the top and bottom margins.

## Dependencies
Depends on global `SP`, `stdscr`, and `curs_set()` from `kernel.c`. Other routines across the subsystem read these flags rather than interacting with this file directly.

## Integration Points
`PDC_sync()` in `window.c` uses `_immed`; `refresh.c` reads `_clear` and `_leaveit`; scrolling code uses `_tmarg/_bmarg/_scroll`; insertion/output code consults `SP->raw_out` to decide whether to translate control characters. This file is purely configuration for those later consumers.

## Risks
`wsetscrreg()` requires `top <= win->_cury <= bottom`, which is stricter than simply validating the region and may reject otherwise sensible region setups depending on cursor position. `idlok()` and `idcok()` are stubs, so callers ported from implementations with hardware insert/delete-line optimization get no effect here.

## Test/Build Signals
Tests should verify flag propagation into downstream behavior: forced full refresh after `clearok()`, cursor visibility with `leaveok()`, scrolling within set margins, and control-character output changes under `raw_output()`. Stub APIs should still return documented success values.
