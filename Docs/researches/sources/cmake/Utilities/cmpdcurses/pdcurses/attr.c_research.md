# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/attr.c

## Purpose
`attr.c` implements window attribute and color state management for the vendored PDCurses library. It controls how current window attributes are set, merged, queried, and applied across existing cells on a line.

## Important APIs/Data Structures
- Attribute toggles/setters:
  - `wattroff`, `attroff`
  - `wattron`, `attron`
  - `wattrset`, `attrset`
  - `standend`, `standout`, `wstandend`, `wstandout`
  - underline helpers: `underend`, `wunderend`, `underscore`, `wunderscore`
- Color and WA_* interfaces:
  - `wcolor_set`, `color_set`
  - `wattr_get`, `attr_get`
  - `wattr_off`, `attr_off`
  - `wattr_on`, `attr_on`
  - `wattr_set`, `attr_set`
- In-place cell attribute updates:
  - `wchgat`, `chgat`, `mvchgat`, `mvwchgat`
- Simple accessor: `getattrs`
- Key data uses are `win->_attrs`, `win->_curx`, `win->_cury`, `win->_y`, and the per-line changed-column markers.

## Control Flow
Simple setters clear, OR, or replace bits in `win->_attrs`, with special color-pair merge logic in `wattron`: if both existing and new attrs carry color, the new color replaces the old one while non-color modifiers are combined. `wattr_get` splits stored attrs into non-color attribute bits and a pair number. `wchgat` is the main mutating path over existing content: it computes `newattr`, determines the target span on the current line, rewrites each cell's attribute bits while preserving text, updates changed-column bounds, and calls `PDC_sync(win)` to propagate the mutation.

## Dependencies
- `curspriv.h`
- Macros from `curses.h` such as `A_COLOR`, `A_ATTRIBUTES`, `COLOR_PAIR`, `PAIR_NUMBER`
- `move`, `wmove`, and `PDC_sync`

## Integration Points
- `waddch` in `addch.c` consumes `win->_attrs` when building new cells.
- Background logic in `bkgd.c` interacts with attribute precedence, especially color-pair replacement.
- Refresh code relies on the changed-column markers updated by `wchgat`.

## Risks
- Color merging rules are implementation-specific and subtle; mistakes here change how window attrs interact with explicit character attrs.
- Several `opts` arguments are intentionally unused to match curses signatures, so portability expectations may exceed actual functionality.
- `wchgat` updates cells in place without changing the window's current attrs, which is correct but easy for maintainers to overlook.

## Test/Build Signals
- Logging covers nearly every API.
- Useful tests include color-pair replacement vs modifier merge, `wattr_get` round-tripping, `wchgat` span semantics with `n == -1`, and underline helper equivalence to generic attribute toggles.
