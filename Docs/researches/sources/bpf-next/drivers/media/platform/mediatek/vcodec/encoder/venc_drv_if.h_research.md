# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.h`
- Purpose: shared encoder public types and function declarations.
- Important symbols/configuration: enum values for input YUV formats, encode start modes, and set-param types; `struct venc_enc_param`, `struct venc_frame_info`, `struct venc_frm_buf`, `struct venc_done_result`; backend externs.
- Dependencies: encoder driver core types.
- Integration role: common ABI between encoder frontend, codec backends, and VPU transport.
- Risks: comments explicitly mark some enum orderings as VPU-related, so numeric stability matters.
- Study notes: `venc_frame_info` is only needed by some firmware flows, notably H.264 extended messaging.
