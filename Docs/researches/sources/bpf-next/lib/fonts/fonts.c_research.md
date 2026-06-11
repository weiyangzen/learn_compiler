# Research: sources/bpf-next/lib/fonts/fonts.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/fonts/fonts.c`
- Purpose: shared console-font infrastructure for importing/exporting font bitmaps, reference-managing user-provided font data, and choosing registered built-in fonts.
- Important symbols: `REFCOUNT(fd)`, `FNTSIZE(fd)`, and `FNTSUM(fd)` encode metadata in words preceding `font_data_t`; `font_data_import()`, `font_data_get()`, `font_data_put()`, `font_data_export()`, `find_font()`, and `get_default_font()` are the main APIs.
- Dependencies: uses kernel allocation/overflow helpers, `font.h`, and architecture conditionals like `__mc68000__`; the built-in font registry is assembled from `CONFIG_FONT_*` options.
- Integration role: bridges raw `struct console_font` data from userspace/fbcon into the kernel’s internal `font_data_t` layout, and exposes the built-in font table used by console backends.
- Risks: reference counting is plain integer mutation, so callers must provide exclusion; internal fonts are detected by `REFCOUNT == 0`, so equality intentionally rejects internal-vs-imported data even if bytes match; `font_data_export()` trusts caller-provided geometry after basic bounds checks.
- Study notes: `font_data_import()` strips per-glyph vertical padding (`vpitch`) while preserving actual glyph pitch; `get_default_font()` is a scoring heuristic based on font preference, resolution, supported dimensions, and a few architecture quirks.
