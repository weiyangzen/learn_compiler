# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_display.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_display.c`
Programs the MCDE display pipeline used by DRM simple display pipe: IRQ handling, mode checking, EXTSRC/overlay/channel/FIFO/formatter setup, DSI vs DPI path selection, enable/disable/update/vblank hooks, and framebuffer address kicks. The active configuration is effectively a single-pipe `EXTSRC0 -> OVL0 -> CH0 -> FIFO A -> formatter` design driven from `mcde_display_init()`; study `mcde_display_enable()` and the helper families (`mcde_configure_*()`), and note risks from hardcoded pipeline choices, exact-pitch requirement, limited bus/pixel-format handling, magic timing/watermark constants, and ignored `mcde_configure_extsrc()` return values.
