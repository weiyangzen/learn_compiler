# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_h264_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_h264_if.c`
- Purpose: H.264 codec-specific encoder backend implementing `venc_common_if`.
- Important symbols/configuration: `venc_h264_inst` owns hardware base, VPU state, work buffers, PPS buffer, frame counters, and optional 34-bit VSI; `h264_enc_alloc_work_buf()` allocates/copies firmware-described working memory; `h264_encode_header()/frame()` run firmware+hardware encode; `h264_enc_set_param()` updates VPU config and resets counters on GOP/intra changes.
- Dependencies: encoder VPU helpers, encoder PM/IRQ wait helpers, hardware registers (`VENC_PIC_BITSTREAM_BYTE_CNT`), backend-independent `venc_enc_param` and frame types.
- Integration role: chosen by `venc_if_init()` for `V4L2_PIX_FMT_H264`; translates generic encoder params into firmware/VSI config and orchestrates H.264-specific framing such as SPS/PPS prepend mode.
- Risks: several buffers are firmware-owned or partially firmware-backed (`RC_CODE`, `SKIP_FRAME`), so allocation/copy rules are nontrivial. Header prepend inserts filler to 128-byte alignment, which is protocol-sensitive. Profile/level mapping rejects some V4L2 enums.
- Study notes: 34-bit IOVA support swaps to widened VSI/work-buffer structs rather than widening everything globally. Skip-frame encoding bypasses hardware IRQ and copies prebuilt bitstream from firmware memory.
