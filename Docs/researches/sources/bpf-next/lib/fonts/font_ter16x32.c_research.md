# Research: sources/bpf-next/lib/fonts/font_ter16x32.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/fonts/font_ter16x32.c`
- Purpose: defines one built-in bitmap console font, `TER16x32`, as static glyph data plus a `struct font_desc` descriptor.
- Important symbols: `FONTDATAMAX` fixes the backing blob size at 16384 bytes; `fontdata_ter16x32` stores raw glyph bytes; `font_ter_16x32` publishes metadata (`idx`, name, `width = 16`, `height = 32`, `charcount = 256`).
- Dependencies: `font.h` supplies `struct font_data`, `struct font_desc`, and the `TER16x32_IDX` enum; `linux/module.h` is included for normal kernel object integration.
- Integration role: this file is pure data; it becomes selectable through the font registry in `fonts.c` when `CONFIG_FONT_TER16x32` is enabled.
- Risks: there is no runtime validation here, so correctness depends on the blob size matching the declared geometry and character count; corruption would surface as bad glyph rendering, not a local error.
- Study notes: comments like `/* 65 */` mark glyph indices/code points; the only logic is the architecture-specific `.pref` value (`5` on `__sparc__`, `-1` otherwise), which feeds default-font selection.
