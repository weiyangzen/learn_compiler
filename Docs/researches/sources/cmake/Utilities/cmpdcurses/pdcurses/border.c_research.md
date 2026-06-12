# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/border.c

## Purpose
Implements border and line-drawing primitives for `WINDOW` objects, including `wborder()`, `box()`, horizontal and vertical line writers, and their `mv*` and wide-character wrappers. The file is responsible for applying window attributes/background rules before stamping line art into the window buffer.

## Important APIs/Data Structures
`wborder()`, `whline()`, `wvline()`, and the `*_set` wrappers are the main entry points. The core data touched is the `WINDOW` structure: `_y` cell storage, `_firstch/_lastch` dirty spans, `_attrs`, `_bkgd`, `_curx/_cury`, and `_maxx/_maxy`. `_attr_passthru()` is the key helper that merges explicit cell attributes with window state.

## Control Flow
Each public wrapper resolves its target window and optional cursor move, then delegates to `wborder()`, `whline()`, or `wvline()`. `wborder()` computes default ACS glyphs when arguments are zero, applies `_attr_passthru()`, writes edge cells directly into `_y`, marks every line dirty, and calls `PDC_sync()`. The line functions compute bounded write ranges from the cursor, overwrite the affected cells, update dirty ranges, and sync.

## Dependencies
Depends on `curspriv.h` definitions for `WINDOW`, attribute masks, ACS constants, `stdscr`, `move()`, `wmove()`, `PDC_sync()`, and logging. Wide-character entry points exist only under `PDC_WIDE` and are thin aliases because PDCurses treats `chtype` and `cchar_t` as equivalent here.

## Integration Points
This file feeds the refresh path by mutating window buffers and dirty metadata that `wnoutrefresh()`/`doupdate()` later consume. Its attribute merge logic must stay aligned with insertion/output routines such as `insch.c` and any backend that interprets `A_COLOR`, `A_UNDERLINE`, or ACS cells.

## Risks
The code writes directly to raw window storage, so incorrect bounds or malformed window geometry would corrupt the backing buffer. Attribute inheritance is subtle: explicit color in the incoming glyph suppresses window/background color inheritance, which can surprise callers if they expect full attribute merging. `whline_set()`/`wvline_set()` reject null pointers rather than falling back to defaults.

## Test/Build Signals
The file includes embedded manpage documentation and extensive `PDC_LOG()` tracing, which suggests it is intended to be stable API surface rather than private glue. Build behavior changes under `PDC_WIDE`; tests should cover default ACS fallback, dirty-range updates, cursor-preserving behavior, and attribute/background interactions.
