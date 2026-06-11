# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.h`
Exports the MediaTek CRTC API used elsewhere: creation, plane checks/disable, async update, and DMA-device lookup, plus shared BPC constants. It is mostly a narrow interface header; the real semantics live in `mtk_crtc.c` and `mtk_plane.h`.
