# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_cursor.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_cursor.c`
- Purpose: hardware cursor plane implementation, including VRAM layout, ARGB8888/ARGB4444 conversion, checksum/signature writing, and cursor register updates.
- Important symbols: `ast_cursor_vram_offset()`, `ast_cursor_calculate_checksum()`, `ast_set_cursor_image()`, `ast_set_cursor_location()`, cursor plane helper funcs, and `ast_cursor_plane_init()`.
- Dependencies/integration: sits on top of generic AST plane infrastructure from `ast_mode.c`; uses DRM shadow-plane helpers, damage tracking, and format-conversion helpers.
- Risks: cursor image path assumes a hardware-specific signature block immediately after pixel data; corruption there could break HWC pickup. Negative cursor coordinates are encoded via hotspot-style offsets rather than negative positions.
- Study notes: if GEM CPU access fails, the code intentionally draws a white square cursor as a fallback diagnostic rather than failing silently.
