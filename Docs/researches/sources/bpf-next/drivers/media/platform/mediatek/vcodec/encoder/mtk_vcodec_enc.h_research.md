# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.h`
- Purpose: small encoder public header for frontend-level helpers and buffer-private data.
- Important symbols/configuration: IRQ status bit definitions, `struct mtk_video_enc_buf` carrying per-buffer parameter changes, and externs for encoder ioctl/m2m ops.
- Dependencies: V4L2 mem2mem, encoder driver types.
- Integration role: shared between encoder frontend and queue/worker code.
- Risks: `param_change` semantics must match `enum mtk_encode_param`.
- Study notes: the private buffer wrapper is how control changes are deferred to the exact frame they apply to.
