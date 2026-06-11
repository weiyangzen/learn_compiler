# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_color.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_color.c`
Minimal DISP_COLOR block driver: enable clock, program width/height, and start the block in bypass/sequence-select mode. It has almost no policy beyond SoC-specific register offsets (`color_offset`), so its role is mainly to keep the path configured and alive inside the DDP chain.
