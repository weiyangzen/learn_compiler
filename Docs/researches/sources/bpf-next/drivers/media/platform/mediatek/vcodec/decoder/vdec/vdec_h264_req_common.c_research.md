# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.c`
- Purpose: Shared helpers for stateless/request-based H.264 decoders. It converts V4L2 H.264 controls into MediaTek firmware-facing structs, builds DPB metadata, and normalizes DPB slot reuse.
- Important symbols/config: Macro helpers `GET_MTK_VDEC_FLAG` and `GET_MTK_VDEC_PARAM`; conversion functions such as `mtk_vdec_h264_copy_sps_params`, `...copy_pps_params`, `...copy_slice_hd_params`, `...copy_decode_params`; DPB utilities `mtk_vdec_h264_fill_dpb_info` and `mtk_vdec_h264_update_dpb`.
- Dependencies: V4L2 H.264 stateless control types, videobuf2 timestamp lookup, DMA-contig plane address lookup, and Linux bitmaps (`DECLARE_BITMAP`, `for_each_set_bit`, `find_first_zero_bit`).
- Integration role: Centralizes format translation so both single-stage and LAT/core H.264 request decoders can share the same control-copying and DPB-mapping logic.
- Risks: DPB matching uses only top/bottom POC equality in `mtk_vdec_h264_dpb_entry_match()`, so duplicates or ambiguous POC reuse could confuse slot reuse. `mtk_vdec_h264_fill_dpb_info()` logs invalid references but does not fully sanitize every output slot after a failed lookup.
- Study notes: `mtk_vdec_h264_update_dpb()` is the most protocol-heavy routine here; it preserves slot identity across frames by matching existing and new DPB entries instead of blindly replacing the array.
