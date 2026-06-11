# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.c`
- Purpose: main V4L2 mem2mem encoder frontend: ioctls, format negotiation, controls, VB2 ops, stream lifecycle, and encode work scheduling.
- Important symbols/configuration: `vidioc_venc_s_ctrl()` maps V4L2 controls into `ctx->enc_params`; `vidioc_try_fmt_out()` clamps/aligned dimensions and plane sizes; `mtk_venc_worker()` performs actual frame encode jobs; `vidioc_encoder_cmd()` implements flush using `empty_flush_buf`; `mtk_vcodec_enc_set_default_params()` seeds queue defaults and colorspace.
- Dependencies: V4L2 mem2mem/VB2 framework, DMA-contig, encoder driver interface (`venc_if_*()`), `mtk_vcodec_enc_ctx` state machine, ordered workqueue owned by device.
- Integration role: this is the userspace-facing encoder logic layered above codec backends. It translates V4L2 semantics into generic `venc_enc_param` / frame-buffer calls.
- Risks: the worker deliberately avoids `dev_mutex` to prevent streamoff deadlocks; that makes state transitions and buffer lifetimes delicate. Flush handling depends on a synthetic zero-payload LAST buffer. Some controls are accepted but lightly validated, and bitrate mode only supports CBR.
- Study notes: H.264 header emission is special-cased: capture buffers may first carry SPS/PPS depending on header mode. Parameter changes are attached to source buffers and applied just before encode.
