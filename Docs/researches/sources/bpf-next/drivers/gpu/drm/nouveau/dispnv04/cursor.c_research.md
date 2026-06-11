# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/cursor.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/cursor.c`
- Purpose: Hardware cursor backend for NV04-era CRTCs.
- Important symbols/config: Implements `nv04_cursor_show/hide/set_pos/set_offset` and `nv04_cursor_init()`. Offset programming writes three VGA CRTC cursor address registers and optionally applies `nv_fix_nv40_hw_cursor()` on Curie-family hardware.
- Dependencies/integration: Invoked through function pointers stored in `struct nouveau_crtc`; relies on register definitions and `nv04_display(dev)->mode_reg`.
- Risks/study notes: Small but hardware-specific; cursor address encoding depends on scan mode and chipset quirks, so mistakes show as broken or misplaced cursors rather than broader modeset failure.
