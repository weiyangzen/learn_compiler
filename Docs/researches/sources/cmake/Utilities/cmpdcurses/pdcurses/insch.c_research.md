# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/insch.c

## Purpose
Implements single-character insertion at the cursor, including translation of control characters and tab/newline expansion. It also offers raw-insert variants and wide-character wrappers.

## Important APIs/Data Structures
The main routine is `winsch()`, with wrappers `insch()`, `mvwinsch()`, `winsrawch()`, and `wins_wch()`. Important `WINDOW` fields include `_y`, `_curx/_cury`, `_maxx`, `_attrs`, `_bkgd`, `_firstch/_lastch`, plus `SP->raw_out` and `TABSIZE`.

## Control Flow
`winsch()` validates the window and cursor bounds, decides whether control-character translation is needed, and either recursively expands tabs/control glyphs or proceeds with raw insertion. In the raw path it merges incoming attributes with window/background attributes, substitutes the background glyph for blank insertions, shifts the row right with `memmove()`, writes the new cell, marks the dirty range through end of line, and calls `PDC_sync()`. Raw variants force `A_ALTCHARSET` on control bytes to bypass translation.

## Dependencies
Depends on `wclrtoeol()` for newline handling, `move()`/`wmove()` wrappers, `PDC_sync()`, and attribute/color conventions shared with `border.c`. `string.h` provides `memmove()`.

## Integration Points
This routine underpins string insertion in `insstr.c` and participates in interactive editing or echo paths that need character-level insertion semantics. Attribute merge behavior must match output APIs to keep inserted cells visually consistent.

## Risks
Recursive expansion for tabs and control characters is simple but makes behavior depend on cursor position and remaining line width. Newline is implemented as `wclrtoeol()` rather than a true line insertion or cursor move, which may surprise callers expecting terminal-like semantics. The control path can emit multiple inserted characters (`^X`) for one input byte, affecting available row space.

## Test/Build Signals
Tests should cover control-character translation, raw bypass behavior, attribute/background inheritance, insertion at the right edge, and dirty-range updates. `PDC_WIDE` adds only thin wrappers, so core semantics remain in `winsch()`.
