# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.h

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.h`
- Purpose: Declares the shared H.264 request-decoder ABI between common helpers and the request-based decoder implementations.
- Important symbols/config: Shared constants (`BUF_PREDICTION_SZ`, `H264_MAX_MV_NUM`, `HW_MB_STORE_SZ`), firmware-facing structs (`mtk_h264_sps_param`, `mtk_h264_pps_param`, `mtk_h264_slice_hd_param`, `slice_api_h264_decode_param`, `mtk_h264_dpb_info`, `h264_fb`), and helper prototypes.
- Dependencies: Pulls in V4L2 H.264 headers, mem2mem, DMA-contig, and MediaTek decoder-driver types from `mtk_vcodec_dec_drv.h`.
- Integration role: Defines the exact layout copied into shared VSI memory by `vdec_h264_req_if.c` and `vdec_h264_req_multi_if.c`; this is effectively the host/firmware contract visible in this subset.
- Risks: Struct layout stability matters. There are explicit reserved fields and packed-style primitive choices, but no compile-time layout assertions here. Any firmware mismatch would be hard to detect from this file alone.
- Study notes: This header is the quickest map of what the firmware expects for H.264 stateless decode: SPS/PPS/slice, scaling matrices, DPB entries, ref lists, and MV sizing helper.
