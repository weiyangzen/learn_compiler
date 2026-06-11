# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_base.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_base.h`
- Purpose: abstract encoder backend interface definition.
- Important symbols/configuration: `struct venc_common_if` with `init`, `encode`, `set_param`, `deinit`.
- Dependencies: encoder context and generic encoder argument types.
- Integration role: `venc_drv_if.c` dispatches through this interface to H.264 or VP8 implementations.
- Risks: backend signature changes affect all codec backends.
- Study notes: symmetric to decoder-side `vdec_common_if`.
