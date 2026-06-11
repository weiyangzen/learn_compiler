# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_if.c`
- Purpose: Request-based H.264 decode path for a simpler single-stage firmware flow. It gathers V4L2 stateless controls, builds ref lists/DPB info locally, copies everything into a local VSI mirror, and runs one firmware decode per frame.
- Important symbols/config: Local decode aggregate `mtk_h264_dec_slice_param`, local/shared `vdec_h264_vsi`, instance state `vdec_h264_slice_inst`, and control-loading helper `get_vdec_decode_parameters()`.
- Dependencies: Uses helpers from `vdec_h264_req_common.h`, V4L2 H.264 reflist builder APIs, `vpu_dec_*`, videobuf2 DMA address lookup, and mem2mem metadata copying.
- Integration role: Registered as `vdec_h264_slice_if`; it looks like the stateless H.264 implementation used when firmware consumes a whole frame’s syntax state directly rather than via LAT/core transcoding.
- Risks: Resolution-change signaling is local-state driven (`vsi_ctx.dec.resolution_changed/realloc_mv_buf`) and then partially suppressed by setting `*res_chg = false` after reallocation. This can make flow subtle for callers. `dec.cap_num_planes` is filled from current queue config, so plane mismatch bugs would propagate directly into firmware-visible state.
- Study notes: The host-side work is mostly in `get_vdec_decode_parameters()`; the actual decode path is short because most semantics are already baked into `vsi_ctx.h264_slice_params`.
