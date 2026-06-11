# Research: sources/bpf-next/drivers/video/fbdev/core/fbcon_ud.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fbcon_ud.c`
- Purpose: `fbcon_bitops` backend for 180-degree software rotation (`FB_ROTATE_UD`).
- Important symbols: `ud_bmove`, `ud_clear`, `ud_putcs`, `ud_cursor`, `ud_update_start`; exported selector `fbcon_set_bitops_ud()`.
- Dependencies/integration: same renderer contract as the other rotation files, but includes both aligned and unaligned glyph packers (`ud_putcs_aligned`, `ud_putcs_unaligned`) because 180-degree output can require bit shifts when font width is not byte-aligned.
- Rotation math: maps both X and Y to mirrored coordinates via `vxres/vyres - (...)`; cursor mask is rotated with `font_glyph_rotate_180()`.
- Risks: unaligned packing path is more complex than CW/CCW and therefore higher risk for bit-order bugs; attribute emulation does in-place style transforms on rotated glyph bytes.
- Study notes: this is the most intricate of the rotation backends due to byte-shift handling.
