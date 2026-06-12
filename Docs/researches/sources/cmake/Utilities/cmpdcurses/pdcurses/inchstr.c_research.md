# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/inchstr.c

## Purpose
Extracts contiguous runs of raw `chtype` cells from the current row of a window. Unlike `instr.c`, it preserves attributes and returns a cell array terminated by zero.

## Important APIs/Data Structures
Main routine is `winchnstr()`, with convenience wrappers for whole-row and move-based variants and wide-character aliases under `PDC_WIDE`. It works directly with the current row pointer `win->_y[win->_cury]`.

## Control Flow
`winchnstr()` validates the window, destination buffer, and count, clamps `n` to the remaining row width, copies cells from the current cursor position into the caller buffer, and appends a zero terminator. Wrapper functions either compute the full remaining width or relocate the cursor before delegating.

## Dependencies
Depends on `move()`/`wmove()` for coordinate wrappers and on the shared `WINDOW` layout. The wide-character family is a straight alias because `cchar_t` is treated like `chtype` in this implementation.

## Integration Points
This file supports callers that need attribute-preserving snapshots, such as copy/paste or serialization logic. It complements `inch.c` and `instr.c` by providing row slices rather than single cells or plain text.

## Risks
The documented return value says these routines return the number of elements read, but the implementation returns `OK` on success, so portable callers may need to follow the actual PDCurses behavior rather than the prose. Full-width wrappers dereference `win` or `stdscr` when computing `n`, so null misuse can fail before delegation.

## Test/Build Signals
Regression coverage should check clamping at the right margin, zero termination, move-based wrappers, and the mismatch between documentation and actual return value. `PDC_WIDE` builds should confirm the aliasing behavior remains consistent.
