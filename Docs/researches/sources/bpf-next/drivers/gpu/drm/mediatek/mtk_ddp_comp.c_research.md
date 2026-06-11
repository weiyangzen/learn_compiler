# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.c`
Implements the DDP component abstraction layer: common MMIO/CMDQ write helpers, generic mini-drivers for simple blocks (dither/dsc/od/postmask/ufoe), the static component-function dispatch table, path discovery helpers, and `mtk_ddp_comp_init()` device binding. This file is the glue between SoC-specific component IDs and generic CRTC logic; study `mtk_ddp_matches[]`, `mtk_find_possible_crtcs()`, and the `mtk_ddp_write*()` helpers, noting that some components use dedicated drivers while others are serviced through generic `mtk_ddp_comp_dev` state installed here.
