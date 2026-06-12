# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/inch.c

## Purpose
Reads a single cell from the current cursor position in a window and returns the full `chtype` payload or stores it through a wide-character pointer. It is the simplest cell-inspection primitive in the set.

## Important APIs/Data Structures
Core APIs are `winch()`, `inch()`, `mvinch()`, `mvwinch()`, and under `PDC_WIDE`, `win_wch()` and friends. It directly accesses `win->_y[win->_cury][win->_curx]`.

## Control Flow
`winch()` null-checks and returns the current cell. Move-based wrappers first call `move()` or `wmove()` and then read the selected cell. Wide-character forms mirror the same behavior but write through `cchar_t *` and return `OK`/`ERR`.

## Dependencies
Relies on the movement layer for cursor relocation and on the invariant that the window’s `_curx/_cury` are in range. `curspriv.h` provides the cell representation and global `stdscr`.

## Integration Points
This function is commonly paired with insertion/copy routines like `insch()` and `copywin()`, since it returns both character and attribute bits. It also supports callers that want raw cell state instead of plain text extracted by `instr.c`.

## Risks
The implementation is intentionally thin and assumes cursor validity; misuse upstream will become direct out-of-bounds access. The wide-character wrappers expose the same underlying single-cell limitation as the narrow version.

## Test/Build Signals
Simple tests should cover stdscr and window-local reads, move-based error handling, and wide-character return semantics when `PDC_WIDE` is enabled. No local buffering or side effects exist beyond cursor movement in the `mv*` variants.
