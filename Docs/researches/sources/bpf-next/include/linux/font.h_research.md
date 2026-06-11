# Research: sources/bpf-next/include/linux/font.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/font.h`
- Purpose: kernel console font geometry/data API, including raw font storage helpers, rotation, lookup, and built-in font descriptors.
- Important symbols:
  - Geometry helpers `font_glyph_pitch()` and `font_glyph_size()`.
  - Opaque-ish `font_data_t` convention with hidden metadata header before the data buffer.
  - Access/lifetime APIs: `font_data_import/get/put/size/is_equal/export`.
  - Rotation helpers for glyphs and full font data.
  - `struct font_desc` and exported built-in font instances.
- Dependencies: math rounding helper, console font type, basic types.
- Integration role: shared infrastructure for console/font loading and transformations.
- Risks: `font_data_t` looks like raw bytes but carries hidden metadata; bypassing helpers would corrupt refcounts/size/checksum handling. Rotation/export callers must supply compatible geometry.
- Study notes: the hidden header layout is documented here, which is important for any low-level debugging of font memory.
