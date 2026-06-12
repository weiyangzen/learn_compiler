# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/scr_dump.c

## Purpose
Serializes and restores `WINDOW` data structures and screen contents to/from files. It provides both generic window dump/load and screen snapshot APIs built on top of that serialization.

## Important APIs/Data Structures
Main APIs are `putwin()`, `getwin()`, `scr_dump()`, `scr_restore()`, and `scr_set()`. The serialization format writes a `"PDC"` marker, a one-byte `DUMPVER`, the raw `WINDOW` struct, and then each row of `chtype` cell data.

## Control Flow
`putwin()` writes the marker, version, serialized `WINDOW`, then each populated row buffer. `getwin()` reads and validates the marker/version, allocates a new `WINDOW` plus `_y`, `_firstch`, `_lastch`, then delegates row allocation to `PDC_makelines()` and fills those rows from the file before touching the window. `scr_dump()` opens a file and dumps `curscr`; `scr_restore()` loads a temporary replacement window and `overwrite()`s it onto `curscr`, then frees the temporary window. `scr_init()` is a no-op and `scr_set()` aliases `scr_restore()`.

## Dependencies
Depends on window allocation/deletion from `window.c`, `overwrite()` from `overlay.c`, and standard stdio/heap allocation routines. The raw `WINDOW` struct layout is part of the persisted format.

## Integration Points
This module is useful for save/restore, diagnostics, and possibly tests that snapshot virtual screen state. Because `scr_restore()` writes onto `curscr`, the normal refresh pipeline will later carry the restored state to the physical screen.

## Risks
The format is intentionally unspecified outside PDCurses and tightly coupled to the in-memory `WINDOW` layout; any struct change requires bumping `DUMPVER` or old dumps become invalid. Serializing the raw struct can also persist transient pointers and flags that are only partly repaired by `getwin()`. The marker read uses four bytes, with the fourth expected to equal `DUMPVER`, which is slightly unusual but consistent with the write order.

## Test/Build Signals
Tests should cover round-tripping a window, version mismatch rejection, restoration into `curscr`, and cleanup on short/truncated files. Any change to `WINDOW` layout should be treated as a build signal that dump compatibility changed.
