# Research: sources/bpf-next/lib/fonts/font_sun12x22.c

Source group: `group-003972-461d6cc62d65`
Grouped report: `Docs/researches/groups/group-003972-461d6cc62d65_research.md`

## `sources/bpf-next/lib/fonts/font_sun12x22.c`
- Purpose: defines a built-in `12x22` bitmap font named `SUN12x22`; like the 8x8 font file, it is data-only apart from the final descriptor.
- Important symbols/configuration: `FONTDATAMAX` is `11264`, which matches `256` glyphs at `22` rows x `2` bytes per row (`12` visible bits padded to `16`). `fontdata_sun12x22` stores the raw glyph table in a `static const struct font_data`. `font_sun_12x22` exports `.idx = SUN12x22_IDX`, `.width = 12`, `.height = 22`, `.charcount = 256`, and a platform-dependent preference: `.pref = 5` on `__sparc__`, otherwise `.pref = -1`.
- Dependencies: includes `"font.h"` and also depends on the compile-time `__sparc__` macro to select preference ranking.
- Integration role: provides a larger built-in console/font option, with explicit architecture bias toward SPARC. The descriptor exposes the font through the same metadata/data interface as other built-in fonts.
- Risks: visible width is `12` but storage pitch is `16` bits per scanline, so consumers must respect descriptor metadata rather than infer geometry from raw bytes. The platform-specific `.pref` makes behavior configuration-sensitive across architectures. As with the 8x8 file, any metadata/data mismatch would break rendering silently.
- Study notes: comments show each row as a 12-bit pattern even though storage uses two bytes, which lines up with the rotation code’s byte-padded pitch model. The file contains the full 256-glyph table, including non-ASCII and box/graphics characters, so it is meant for a full console character repertoire rather than a minimal Latin subset.
