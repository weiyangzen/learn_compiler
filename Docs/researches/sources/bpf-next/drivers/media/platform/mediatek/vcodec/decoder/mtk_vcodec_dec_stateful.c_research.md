# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateful.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateful.c`
- Purpose: stateful-decoder-specific formats, control setup, header parsing flow, worker implementation, and resolution-change handling.
- Important symbols: fixed `mtk_video_formats[]` for H264/VP8/VP9 input and MT21C capture; `vb2ops_vdec_stateful_buf_queue()` bootstraps header parsing from initial OUTPUT buffers; `mtk_vdec_worker()` runs decode jobs and handles the special empty-flush buffer; `mtk_vdec_pic_info_update()` and `mtk_vdec_queue_res_chg_event()` manage dynamic resolution changes.
- Dependencies/integration: plugs into the common frontend through `mtk_vdec_8173_pdata`; depends heavily on `vdec_if_get_param/decode` semantics for display/free buffer draining.
- Risks/study notes: display/free-buffer management is subtle, with `used`, `queued_in_vb2`, and `queued_in_v4l2` tracking buffer ownership across driver and codec; `mtk_vdec_pic_info_update()` uses `||` when comparing width/height equality, so it suppresses update unless both dimensions changed.
