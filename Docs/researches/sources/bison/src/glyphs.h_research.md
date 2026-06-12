# Research: sources/bison/src/glyphs.h

## Purpose
This header declares the small glyph catalog Bison uses for human-facing grammar and automaton rendering. It centralizes printable symbols such as the rule arrow, item dot, empty-production marker, and derivation separator so output code can stay locale-aware without hardcoding Unicode literals everywhere.

## Important APIs/Data Structures
`glyph_buffer_t` is a fixed-size storage type sized for a multibyte glyph plus terminator and, for `down_arrow`, a trailing space. The main API is `glyphs_init()`, which initializes exported global buffers and width integers. Exported globals include `arrow`, `dot`, `down_arrow`, `empty`, `derivation_separator`, and their corresponding display widths.

## Control Flow
There is no runtime logic in this header. Its control role is contract definition: callers must invoke `glyphs_init()` early, then treat the glyph buffers and widths as read-only process-global formatting data.

## Dependencies
The file is intentionally self-contained and avoids pulling in other project headers. That makes it cheap to include from reporting and diagnostic code.

## Integration Points
`main.c` initializes the glyph set during process startup. Grammar-printing code in `gram.c` uses `dot` and `empty` while rendering items and rules, and other reporting code can use the same globals for consistent textual presentation.

## Risks
The API is global-state based, so callers depend on correct startup ordering. Width tracking is separate from buffer contents; any future glyph additions must keep byte storage and display-width accounting in sync or diagnostics can misalign in multibyte locales.

## Test/Build Signals
`local.mk` includes `src/glyphs.h` and its paired implementation in the `src_bison_SOURCES` list, so this header is part of the shipped binary build. There are no direct tests here; practical verification comes from readable reports, item dumps, and locale-sensitive formatting paths that consume these globals.
