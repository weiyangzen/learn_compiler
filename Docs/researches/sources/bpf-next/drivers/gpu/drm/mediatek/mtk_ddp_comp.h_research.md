# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.h`
Defines the DDP component interface: type enum, `struct mtk_ddp_comp`, large `struct mtk_ddp_comp_funcs` vtable, and inline wrappers used everywhere else. This header is the key abstraction boundary for MediaTek display composition; understanding which callbacks are optional explains many conditionals in `mtk_crtc.c` and `mtk_ddp_comp.c`.
