# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_if.c`
- Purpose: Legacy/non-request H.264 decoder path. It parses Annex B start codes, optionally copies PPS NAL data into a header buffer, submits decode metadata to firmware, and manages free/display frame rings exposed by firmware.
- Important symbols/config: NAL constants (`NAL_NON_IDR_SLICE`, `NAL_IDR_SLICE`, `NAL_H264_PPS`), buffer sizes (`BUF_PREDICTION_SZ`, `H264_MAX_FB_NUM`, `HDR_PARSING_BUF_SZ`), shared structs (`vdec_h264_vsi`, `vdec_h264_dec_info`, `h264_ring_fb_list`), and entrypoints `vdec_h264_init/decode/get_param/deinit`.
- Dependencies: Uses `vpu_dec_init/start/end/reset`, MediaTek DMA allocators for prediction and MV buffers, V4L2 mem2mem buffer queues, and interrupt wait (`mtk_vcodec_wait_for_done_ctx`).
- Integration role: Registered as `vdec_h264_if`; it is the simpler firmware-driven H.264 path where firmware owns most decode state and returns pic/crop/DPB info plus free/display buffers through shared ring lists.
- Risks: `get_mv_buf_size()` truncates by macroblock units with plain division; unusual non-multiple-of-16 sizes rely on firmware/pic info alignment. Only PPS NAL payload is copied to `hdr_buf`; malformed start codes immediately fail. Ring-buffer corruption is guarded only by basic index/count validation.
- Study notes: Compare this with the request-based files: this file keeps more decode semantics inside firmware and exposes host-side frame-buffer recycling through `list_free`/`list_disp`.
