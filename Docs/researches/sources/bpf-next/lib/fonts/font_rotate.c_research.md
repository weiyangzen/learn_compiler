# Research: sources/bpf-next/lib/fonts/font_rotate.c

Source group: `group-003972-461d6cc62d65`
Grouped report: `Docs/researches/groups/group-003972-461d6cc62d65_research.md`

## `sources/bpf-next/lib/fonts/font_rotate.c`
- Purpose: implements bitmap rotation helpers for single glyphs and whole font datasets in 90-degree steps, exporting the public rotation APIs with `EXPORT_SYMBOL_GPL`.
- Important symbols/configuration: `font_glyph_bit_pitch()` rounds visible width up to a byte boundary via `round_up(width, 8)`. `__font_glyph_pos()` converts `(x, y)` into a byte offset plus MSB-first bit mask. `font_glyph_test_bit()` and `font_glyph_set_bit()` are the core accessors. `__font_glyph_rotate_90/180/270()` perform the actual remap, with `shift = (8 - (dim % 8)) & 7` compensating for padding bits in non-byte-aligned glyph widths/heights. Public wrappers `font_glyph_rotate_90/180/270()` zero the destination buffer before rotating.
- Dependencies: Linux helpers from `<linux/errno.h>`, `<linux/export.h>`, `<linux/math.h>`, `<linux/overflow.h>`, `<linux/slab.h>`, `<linux/string.h>`, plus `"font.h"` for `font_data_t`, `font_glyph_size()`, and `font_data_buf()`.
- Integration role: `font_data_rotate()` is the higher-level API for rotating an entire font’s glyph table. It handles quarter-turn normalization with `steps %= 4`, computes source/destination cell sizes, checks `charcount * d_cellsize` with `check_mul_overflow()`, allocates or reuses a buffer with `kmalloc_array()`/`kfree()`, and returns either rotated raw glyph bytes or an `ERR_PTR`.
- Risks: callers must size output buffers correctly for quarter-turn rotations where width/height swap, and the function explicitly returns raw glyph bytes, not a full `font_data_t`. The buffer reuse contract is subtle: `buf` may be freed/replaced, and `bufsize` must track the allocated size if reuse is desired. There is no explicit guard against nonsensical geometry; correctness assumes valid width/height/charcount metadata from callers.
- Study notes: the implementation is MSB-first and padding-aware, which explains the `shift` math. Whole-font rotation is intentionally optimized around contiguous fixed-size glyph cells rather than per-glyph allocation, making it suitable for console reorientation paths.
