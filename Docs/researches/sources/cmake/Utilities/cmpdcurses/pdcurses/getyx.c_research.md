# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/getyx.c

## Purpose
Supplies small accessor helpers around `WINDOW` geometry and cursor metadata, plus `setsyx()` support for the virtual screen cursor. Most of the named `get*yx` interfaces are macros elsewhere; this file implements the function-form helpers that back related APIs.

## Important APIs/Data Structures
Functions include `getbegy()`, `getbegx()`, `getcury()`, `getcurx()`, `getpary()`, `getparx()`, `getmaxy()`, `getmaxx()`, and `setsyx()`. The relevant structures are `WINDOW` coordinate fields and `curscr->_leaveit`.

## Control Flow
Each accessor is a trivial null-check plus field return. `setsyx()` operates on `curscr`: if either coordinate is `-1` it sets `_leaveit`, otherwise it clears leave-ok mode and moves `curscr` with `wmove()`.

## Dependencies
Depends on global `curscr`, `wmove()`, and the `WINDOW` field layout from `curspriv.h`. Macro-based interfaces like `getyx()` itself are documented here but not implemented as functions in this file.

## Integration Points
Panel, window, and refresh code use these accessors or the equivalent macros to compute positions and sizes. `setsyx()` affects where `doupdate()` ultimately places the physical cursor when leave-ok is not active.

## Risks
Coverage is intentionally thin: `setsyx()` quietly does nothing if `curscr` is null, and it does not validate the requested coordinates beyond what `wmove()` enforces. Consumers expecting macro semantics need to remember that only some interfaces map to actual functions here.

## Test/Build Signals
The file is mostly API plumbing; regression coverage should focus on `setsyx()` toggling leave-ok correctly and preserving valid cursor moves on `curscr`. Null-window behavior for the simple getters is well defined as `ERR`.
