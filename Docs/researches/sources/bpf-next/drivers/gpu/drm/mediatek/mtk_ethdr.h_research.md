# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ethdr.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ethdr.h`
Purpose: public interface for ETHDR control from other MediaTek DRM code. Important symbols: start/stop, clock enable/disable, global config, per-layer config, blend mode query, and vblank callback registration APIs. Dependencies: opaque use of `struct device`, `struct cmdq_pkt`, and `struct mtk_plane_state`, so consumers must already be in the MediaTek DRM/CMDQ stack. Integration role: thin contract layer between pipeline orchestration code and `mtk_ethdr.c`. Risks/study notes: header exposes no capability structs or versioning, so behavior differences are implicit in the implementation.
