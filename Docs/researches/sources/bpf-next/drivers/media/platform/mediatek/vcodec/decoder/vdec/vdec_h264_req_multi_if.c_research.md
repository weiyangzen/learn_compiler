# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_multi_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_multi_if.c`
- Purpose: More advanced H.264 stateless decoder supporting both LAT/core split and single-core modes, with two VSI layouts (`vsi` and `vsi_ext`) selected by hardware capability.
- Important symbols/config: Error enum `vdec_h264_core_dec_err_type`, share object `vdec_h264_slice_share_info`, dual VSI families (`vdec_h264_slice_vsi`, `..._ext`), and dispatch function pointer `inst->decode` chosen in `vdec_h264_slice_init()`.
- Dependencies: Shared H.264 request helpers, V4L2 reflist builder APIs, MediaTek LAT/core message queue, firmware interface (`vpu_dec_start/core/core_end`), capability probes (`IS_VDEC_SUPPORT_EXT`, `IS_VDEC_INNER_RACING`), and device-tree compatibility checks in `vdec_h264_insert_startcode()`.
- Integration role: This is the flexible H.264 backend for newer hardware. It can do pure single-core decode or LAT/core decode, and has separate codepaths for extended firmware ABI versus older ABI.
- Risks: `data[2]` is passed to `vpu_dec_start()` in multiple paths without obvious initialization in this visible code; correctness depends on firmware ignoring it or on hidden conventions. The MT8192/MT8195 start-code padding workaround mutates the bitstream buffer in place. Field decoding is explicitly rejected and latched via `is_field_bitstream`.
- Study notes: The file’s main design point is capability-based branching. Read `vdec_h264_slice_init()` first, then only the selected decode path (`single`, `lat`, `ext`, or non-`ext`) to avoid getting lost in duplicated logic.
