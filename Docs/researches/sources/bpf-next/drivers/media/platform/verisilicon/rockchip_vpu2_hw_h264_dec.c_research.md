# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_h264_dec.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_h264_dec.c`
Purpose: programs the Rockchip VDPU2 H.264 stateless decoder for one frame. It translates V4L2 stateless H.264 controls in `ctx->h264_dec.ctrls` into hardware register writes, then starts decode in `rockchip_vpu2_h264_dec_run()`.

Important symbols/configuration: the file is mostly register field macros for SWREG 50-115 and DPB reference slots. `set_params()` maps SPS/PPS/decode params to mode/endian/field/CABAC/QP/frame-number registers. `set_ref()` writes P/B reference lists, long-term/valid bitmaps, and all DPB DMA addresses. `set_buffers()` binds bitstream, destination frame, optional direct-MV buffer for higher profiles, and the auxiliary qtable buffer.

Dependencies/integration: depends on `hantro_h264_dec_prepare_run()`, `hantro_end_prepare_run()`, `hantro_h264_get_ref_nbr()`, `hantro_h264_get_ref_buf()`, `hantro_get_src_buf()/dst_buf()`, VB2 DMA helpers, and V4L2 H.264 control structs. It is selected as the H.264 decode `run` op by Rockchip VDPU2 variants in `rockchip_vpu_hw.c`.

Risks/study notes: field handling is subtle; bottom-field output and DMV offsets depend on width/MB geometry. Many register values are hard-coded policy choices (`DEC_MAX_BURST(16)`, reference buffer disabled, start bit 0). The `profile_idc > 66` branches gate motion-vector output and DMV layout, so profile/chroma mismatches are likely failure points.
