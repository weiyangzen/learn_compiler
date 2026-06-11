# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_display_regs.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_display_regs.h`
Provides the MCDE display-engine register map and bit definitions: interrupts, external source, overlays, channels, FIFO control, TV/DPI timing, sync configuration, and DSI formatter-side registers visible from the display block. This is the hardware ABI layer for `mcde_display.c`; useful study anchors are `MCDE_EXTSRCXCONF_*`, `MCDE_OVLX*`, `MCDE_CHNLX*`, `MCDE_CRX*`, and the formatter register families.
