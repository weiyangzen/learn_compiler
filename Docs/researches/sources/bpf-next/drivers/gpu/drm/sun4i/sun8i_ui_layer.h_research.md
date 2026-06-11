# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.h`
Purpose: UI-layer register definitions and constructor prototype.

- Important symbols: per-layer register macros for attribute/size/coord/pitch/address, overlay size register, alpha/format field masks, and alpha mode constants.
- Dependencies: DRM plane types and mixer register layout assumptions.
- Integration role: shared hardware description for UI plane programming in `sun8i_ui_layer.c`.
- Risks/study notes: `COORD` and bottom-address macros exist here but are not used in the visible implementation, which is useful when checking whether positioning or interlaced paths are handled elsewhere.
