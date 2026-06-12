# Research: sources/cmake/Utilities/cmpdcurses/common/acsuni.h

## Purpose
`acsuni.h` defines the Unicode-flavored alternate character set lookup table for the vendored PDCurses implementation. It maps ACS slots to Unicode code points for arrows, block elements, box drawing, mathematical symbols, and similar terminal UI glyphs.

## Important APIs/Data Structures
- Global definition: `chtype acs_map[128]`.
- Notable mappings include:
  - arrows: `0x2192`, `0x2190`, `0x2191`, `0x2193`
  - full block: `0x2588`
  - line-drawing glyphs like `0x2518`, `0x2510`, `0x250c`, `0x2514`, `0x2500`, `0x2502`, `0x253c`
  - symbols such as degree, plus/minus, pi, not-equal, sterling.

## Control Flow
No runtime logic exists here; it is a static glyph table chosen for Unicode-capable rendering paths.

## Dependencies
- Requires `chtype` and `PDC_ACS` from the including PDCurses context.

## Integration Points
- Supports ACS and WACS macros declared in `curses.h`.
- Likely paired with wide-character or Unicode-aware builds/backends where glyph code points can be emitted directly.

## Risks
- As with `acs437.h`, this is a global definition and must not be compiled into multiple conflicting translation units.
- Correct display depends on the rendering backend handling Unicode values in `chtype` as intended.

## Test/Build Signals
- Build signals are limited to successful inclusion and linkage.
- Runtime verification is visual and backend-dependent: Unicode box-drawing and symbol output should match macro expectations.
