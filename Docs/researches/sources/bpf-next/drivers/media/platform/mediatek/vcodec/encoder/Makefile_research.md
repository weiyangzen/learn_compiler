# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/Makefile

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/Makefile`
- Purpose: Kbuild manifest for the MediaTek encoder module.
- Important symbols/configuration: builds `mtk-vcodec-enc.o` from the encoder core, PM, driver-if, VPU-if, and codec backends (`venc_h264_if.o`, `venc_vp8_if.o`).
- Dependencies: gated by `CONFIG_VIDEO_MEDIATEK_VCODEC`.
- Integration role: packages the encoder-side stack as one kernel object.
- Risks: missing object entries would silently drop codec support.
- Study notes: only H.264 and VP8 backends are listed in this subset.
