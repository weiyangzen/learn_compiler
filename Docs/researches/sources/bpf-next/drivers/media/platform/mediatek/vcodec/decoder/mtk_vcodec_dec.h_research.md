# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.h`
- Purpose: public decoder frontend declarations and per-buffer private structure.
- Important symbols: decoder geometry limits, `struct vdec_fb`, and `struct mtk_video_dec_buf` which overlays capture-frame metadata and source-bitstream metadata on top of `v4l2_m2m_buffer`.
- Dependencies/integration: included by core/frontend/stateful/stateless/HW code; externs expose pdata variants and ioctl/M2M ops tables.
- Risks/study notes: the `union` inside `mtk_video_dec_buf` means source and capture buffer roles must stay disjoint and correctly inferred from queue type.
