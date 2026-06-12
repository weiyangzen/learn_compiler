# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/addch.c

## Purpose
`addch.c` implements single-character output for the vendored PDCurses core. It is the fundamental text-emission path for writing a `chtype` into a `WINDOW`, handling cursor movement, wrapping, scrolling, control-character translation, background and attribute merging, and immediate/synchronized refresh behavior.

## Important APIs/Data Structures
- Core routine: `waddch(WINDOW *win, const chtype ch)`
- Convenience wrappers:
  - `addch`, `mvaddch`, `mvwaddch`
  - `echochar`, `wechochar`
  - raw variants: `addrawch`, `waddrawch`, `mvaddrawch`, `mvwaddrawch`
  - wide wrappers under `PDC_WIDE`: `add_wch`, `wadd_wch`, `mvadd_wch`, `mvwadd_wch`, `echo_wchar`, `wecho_wchar`
- Uses `WINDOW` fields such as `_curx`, `_cury`, `_maxx`, `_maxy`, `_bmarg`, `_attrs`, `_bkgd`, `_y`, `_firstch`, `_lastch`, `_immed`, `_sync`.

## Control Flow
`waddch` begins with null/state and bounds checks. It splits the incoming `chtype` into `text` and `attr`, then chooses between two major paths:
- Translation path for tabs, newlines, backspace, carriage return, DEL, and other control characters when raw output is disabled and `A_ALTCHARSET` is not set. Tabs recursively emit spaces, newline clears to end of line and may scroll, backspace/carriage return reposition the cursor, and other controls become `^X` sequences.
- Normal character path merges attributes and background:
  - if the incoming character lacks color, current window attrs are merged in
  - background attrs are applied with color-precedence rules
  - a space adopts the background character
  - changed-region markers are updated only when the cell contents actually differ
  - cursor advancement may wrap to column zero and scroll at the bottom margin

Finally it writes back `_curx/_cury`, performs immediate refresh if `_immed` is set, and propagates change notification with `wsyncup` if `_sync` is enabled.

## Dependencies
- `curspriv.h`
- Indirectly uses `wclrtoeol`, `wscrl`, `move`, `wmove`, `wrefresh`, `wsyncup`, and logging via `PDC_LOG`.

## Integration Points
- Higher-level string output functions in `addstr.c` repeatedly call `waddch`.
- Attribute and background semantics from `attr.c` and `bkgd.c` directly affect this function's merge behavior.
- Refresh and synchronization policies interact with broader window-tree update logic elsewhere in PDCurses.

## Risks
- Off-by-one behavior around `_maxx` and `_maxy` is sensitive because the code treats these fields as inclusive maxima.
- Recursive handling of tabs and control-character expansion means a single logical input can trigger multiple cell writes and scroll behavior.
- Raw-output and altcharset rules are intertwined; changing them could break legacy control-character display expectations.
- The wide-character wrappers are thin aliases because `cchar_t` equals `chtype` here, which may hide portability differences relative to other curses implementations.

## Test/Build Signals
- The file is heavily instrumented with `PDC_LOG`.
- Behaviorally rich edge cases are obvious test targets: tabs near the right edge, newline at bottom margin with/without scroll, control-character rendering, background substitution for spaces, and unchanged-cell optimization.
- Wide-character behavior is compile-time gated by `PDC_WIDE`.
