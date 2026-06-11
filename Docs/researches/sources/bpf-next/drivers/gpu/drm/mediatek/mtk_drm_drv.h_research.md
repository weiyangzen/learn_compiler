# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.h

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.h`
- Purpose: shared header for MediaTek DRM master/subdriver coordination.
- Important symbols/config: defines synthetic component IDs (`DDP_COMPONENT_DRM_OVL_ADAPTOR`), CRTC path enum, route descriptors, `struct mtk_mmsys_driver_data`, and `struct mtk_drm_private` holding per-MMSYS component nodes, component descriptors, mutex device, and cross-MMSYS links.
- Dependencies/integration: included by the block drivers in this subset so they can reference shared private data, component IDs, and external platform driver declarations.
- Risks: the header tightly couples many subdrivers to one private layout; fields like `suspend_state` and `mbox_index` exist but are not exercised in the visible subset, so understanding full lifecycle requires code outside this prompt.
- Study notes: this header is the control-plane schema for the rest of the directory; reading it before `mtk_drm_drv.c` makes the multi-MMSYS and pseudo-component mechanics much easier to follow.
