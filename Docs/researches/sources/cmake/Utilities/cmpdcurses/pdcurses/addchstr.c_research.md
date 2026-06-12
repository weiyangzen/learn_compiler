# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/addchstr.c

## Purpose
`addchstr.c` implements direct insertion of `chtype` or `cchar_t` arrays into a window line. Unlike `waddch`, these routines copy pre-formed cells without interpreting control characters or advancing the cursor.

## Important APIs/Data Structures
- Core function: `waddchnstr(WINDOW *win, const chtype *ch, int n)`
- Wrappers:
  - `addchstr`, `addchnstr`, `waddchstr`
  - `mvaddchstr`, `mvaddchnstr`, `mvwaddchstr`, `mvwaddchnstr`
  - wide aliases under `PDC_WIDE`: `wadd_wchnstr`, `add_wchstr`, `add_wchnstr`, `wadd_wchstr`, `mvadd_wchstr`, `mvadd_wchnstr`, `mvwadd_wchstr`, `mvwadd_wchnstr`
- Uses `WINDOW` storage arrays `_y`, `_firstch`, `_lastch`, and current cursor position `_curx/_cury`.

## Control Flow
`waddchnstr` validates inputs, fixes `n` to the remaining width when `n == -1` or too large, then iterates across the source cells until count exhaustion or a terminating zero cell. For each differing destination cell, it updates min/max changed-column tracking and copies the new cell value. Cursor position is intentionally left unchanged. The other functions are thin wrappers that either target `stdscr`, move the cursor first, or forward wide-character aliases to the same implementation.

## Dependencies
- `curspriv.h`
- Standard `string.h` is included but the implementation uses manual iteration rather than bulk copying.

## Integration Points
- This path is appropriate when callers already have fully attributed `chtype` data, such as from `inch()`-style operations or prepared line buffers.
- Changed-range tracking feeds into refresh logic elsewhere in PDCurses.

## Risks
- The loop stops on `*ch == 0`, which treats a zero `chtype` as string termination; that is fine for conventional strings but could be surprising if callers expect arbitrary binary cell arrays.
- No special-character translation or line wrapping occurs, so misuse differs sharply from `waddch`/`waddstr` semantics.
- The function does not call `PDC_sync` or refresh directly, so callers relying on immediate propagation need other paths.

## Test/Build Signals
- `PDC_LOG` traces changed-range updates.
- Good test cases include partial-width writes, unchanged-cell avoidance, `n == -1`, and cursor preservation after writes.
