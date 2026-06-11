# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_plane.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_plane.h`
Purpose: private MediaTek DRM plane state definitions. Important symbols: AFBC geometry constants, `struct mtk_plane_pending_state`, `struct mtk_plane_state`, the `to_mtk_plane_state()` cast helper, and `mtk_plane_init()` prototype. Dependencies: DRM plane/color-encoding types and DMA address types. Integration role: captures the hardware-facing plane state that other MediaTek display blocks consume after atomic validation. Risks/study notes: pending state blends configuration, enable, and async flags into one struct, so readers must interpret combinations correctly.
