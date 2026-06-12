# Research: sources/bison/src/glyphs.c

- Purpose: Initializes the Unicode or ASCII fallback glyphs used when printing derivations and other graphical symbols.
- Important APIs/data structures: Global glyph buffers and display widths for `arrow`, `down_arrow`, `dot`, `empty`, plus `derivation_separator`; helper callbacks `on_success` and `on_failure`; `glyph_set`; exported `glyphs_init`.
- Control flow: `glyphs_init` attempts to convert Unicode code points to the current multibyte locale representation, falls back to ASCII strings when conversion fails, computes display widths with `mbswidth`, and adds a trailing space to `down_arrow`.
- Dependencies: `glyphs.h`, `unicodeio.h`, `mbswidth.h`, standard string helpers, and assertions.
- Integration points: `derivation.c` depends on these buffers and widths for both flat and tree-style counterexample rendering.
- Risks: Correct formatting depends on locale-aware multibyte conversion and width calculation; fallback strings must remain short enough for the fixed-size glyph buffers.
- Test/build signals: Unicode-vs-fallback behavior and measured widths are observable through derivation rendering output across different locale/build environments.
