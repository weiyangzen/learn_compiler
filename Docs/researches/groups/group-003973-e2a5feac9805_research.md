## `sources/bpf-next/lib/fonts/font_sun8x16.c`

Purpose: defines a built-in 8x16 bitmap font as static data and exposes it through `const struct font_desc font_sun_8x16` for whatever font registry/console path consumes `font_desc` objects.

Important symbols/configuration:
- `FONTDATAMAX 4096`: matches `256 chars * 16 bytes/glyph`, consistent with `.width = 8`, `.height = 16`, `.charcount = 256`.
- `static const struct font_data fontdata_sun8x16`: owns the raw glyph blob. The leading `{ 0, 0, FONTDATAMAX, 0 }` is opaque here; visible users only consume `.data`.
- `const struct font_desc font_sun_8x16`: key exported descriptor with `SUN8x16_IDX`, `"SUN8x16"`, dimensions, count, and `data = fontdata_sun8x16.data`.
- `#ifdef __sparc__`: platform-specific preference score, `10` on SPARC and `-1` elsewhere.

Dependencies:
- `font.h` supplies `struct font_data`, `struct font_desc`, and `SUN8x16_IDX`.
- No functions or dynamic initialization are visible; this is pure compile-time data.

Integration role:
- Acts as a static font asset for text rendering paths that select fonts by descriptor metadata and then index into the packed bitmap table.

Risks:
- Entire file is hand-maintained binary-like data; off-by-one edits or glyph order mistakes are hard to review.
- Metadata and blob size must stay synchronized; a wrong `width`/`height`/`charcount` would silently corrupt indexing.
- Consumers must already know the row packing convention for 8-bit-wide glyphs.

Study notes:
- Each glyph is 16 bytes, effectively one byte per row.
- Inline comments mark character positions, including control/extended glyphs and box-drawing patterns.
- There is no behavior here to study beyond storage layout and descriptor wiring.

## `sources/bpf-next/lib/fonts/font_ter10x18.c`

Purpose: defines a built-in 10x18 bitmap font (`TER10x18`) and publishes it as `font_ter_10x18`, again as static data rather than executable logic.

Important symbols/configuration:
- `FONTDATAMAX 9216`: matches `256 chars * 18 rows * 2 bytes/row`, consistent with a 10-pixel-wide glyph stored in 16-bit row slots.
- `static const struct font_data fontdata_ter10x18`: packed glyph store; comments include both character codes and ASCII-art bit patterns, which makes verification easier than the `sun8x16` file.
- `const struct font_desc font_ter_10x18`: descriptor with `TER10x18_IDX`, `"TER10x18"`, `.width = 10`, `.height = 18`, `.charcount = 256`, and the data pointer.
- `#ifdef __sparc__`: platform preference is `5` on SPARC, `-1` elsewhere.
- `<linux/module.h>` is included but not visibly used in this snippet.

Dependencies:
- `font.h` provides the font structs and `TER10x18_IDX`.
- `<linux/module.h>` suggests kernel build/module context, though no visible macros or module metadata use it here.

Integration role:
- Supplies a higher-resolution font option to the same font-selection/rendering infrastructure as other built-in fonts.
- The `.pref` field likely influences default font choice on specific architectures, but only the value assignment is visible here.

Risks:
- Same manual-data risk as `font_sun8x16`, though the ASCII-art comments reduce review ambiguity.
- 10-bit glyphs depend on consumers interpreting the two-byte-per-row packing exactly as intended.
- Unused includes can hide historical coupling or drift if the file is trimmed/refactored later.

Study notes:
- Each glyph occupies 36 bytes: 18 rows, 2 bytes per row.
- The file includes printable ASCII, extended characters, shading, and box-drawing glyphs, so it likely targets console-style rendering rather than minimal ASCII output.
- No functions are present; the main things to inspect are packing format, descriptor fields, and architecture preference values.
