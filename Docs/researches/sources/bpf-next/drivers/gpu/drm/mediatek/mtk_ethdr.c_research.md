# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ethdr.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ethdr.c`
Purpose: driver for MediaTek ETHDR mixer/HDR pipeline blocks, mainly configuring mixer layers, bypassing HDR FE/BE stages, handling clocks/reset, and optional vblank IRQ forwarding. Important symbols: `struct mtk_ethdr`, `struct mtk_ethdr_comp`, component IDs in `enum mtk_ethdr_comp_id`, layer programming in `mtk_ethdr_layer_config()`, and global setup in `mtk_ethdr_config()`. Dependencies: MediaTek CMDQ/MMSYS/DDP helpers, DRM blend/framebuffer metadata, bulk clocks, reset controls, and component framework. Integration role: acts as a sub-block used by the MediaTek display pipeline; `mmsys_dev` is injected at bind time and mixer programming is emitted through CMDQ packets. Risks/study notes: probe uses `of_iomap()` for each subnode index and does not validate each mapping here; layer disable is done by zeroing source size rather than clearing enable due to hardware behavior; only indices `< 4` are handled; config currently hard-bypasses HDR processing registers rather than exposing policy.
