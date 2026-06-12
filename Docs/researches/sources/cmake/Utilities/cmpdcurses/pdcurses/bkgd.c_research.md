# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/bkgd.c

## Purpose
`bkgd.c` implements window background management for the vendored PDCurses library. It provides both lazy background-setting APIs and eager background-application APIs that immediately rewrite every cell in a window to reflect a new background character and attribute set.

## Important APIs/Data Structures
- Core functions:
  - `wbkgd(WINDOW *win, chtype ch)`
  - `wbkgdset(WINDOW *win, chtype ch)`
  - `getbkgd(WINDOW *win)`
- `stdscr` wrappers:
  - `bkgd`, `bkgdset`
- Wide aliases under `PDC_WIDE`:
  - `wbkgrnd`, `bkgrnd`, `wbkgrndset`, `bkgrndset`, `wgetbkgrnd`, `getbkgrnd`
- Uses `win->_bkgd`, line buffers `win->_y`, and changed-region propagation via `touchwin` and `PDC_sync`.

## Control Flow
`wbkgdset` is the simple setter: ensure a blank character exists if the incoming `chtype` lacks one, then store it in `win->_bkgd`. `wbkgd` performs the heavy rewrite:
1. Return early for null windows or unchanged backgrounds.
2. Decompose old and new backgrounds into color, non-color attributes, and character.
3. Call `wbkgdset` to install the new background.
4. Iterate every cell in the window and:
   - replace colors only when the cell used the old background color
   - strip old background non-color attrs, then OR in new ones
   - replace the character only if the cell contained the old background character
5. Mark the whole window touched and synchronize.

Wide-character functions are thin wrappers because `cchar_t` is equivalent to `chtype` in this PDCurses build.

## Dependencies
- `curspriv.h`
- `touchwin`, `PDC_sync`
- Attribute/color macros from `curses.h`

## Integration Points
- `waddch` consults `win->_bkgd` when composing new cells, so lazy `wbkgdset` affects future writes.
- Eager `wbkgd` is used when callers expect existing screen contents to be restyled immediately.

## Risks
- Full-window rewrites are O(height * width), so repeated background changes can be expensive.
- The semantics intentionally mirror historical System V behavior, including nuanced color/background replacement rules; seemingly small changes would alter compatibility.
- Because color updates only occur when a cell had the old background color, cells with explicit colors may retain mixed visual states by design.

## Test/Build Signals
- Logging is present for all entry points.
- Important tests include no-op behavior on unchanged backgrounds, blank-character defaulting, immediate restyling of existing blanks/non-blanks, and wide-wrapper null checks.
