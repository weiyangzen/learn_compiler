# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_hevc_req_multi_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_hevc_req_multi_if.c`
- Purpose: Stateless HEVC decoder using a LAT/core split pipeline. It translates V4L2 HEVC controls into firmware-facing SPS/PPS/scaling/decode-param structs, allocates MV and wrap buffers, and coordinates LAT/core execution through the message queue.
- Important symbols/config: `VDEC_HEVC_WRAP_SZ`, `HEVC_MAX_MV_NUM`, conversion macros `GET_HEVC_VDEC_FLAG/PARAM`, HEVC syntax structs (`mtk_hevc_sps_param`, `mtk_hevc_pps_param`, `mtk_hevc_slice_header_param`, `slice_api_hevc_decode_param`), shared VSI `vdec_hevc_slice_vsi`, and share object `vdec_hevc_slice_share_info`.
- Dependencies: V4L2 HEVC stateless controls, MediaTek VPU and LAT/core queue helpers, DMA buffer allocation, and capture-buffer timestamp/address resolution via videobuf2.
- Integration role: Registered as `vdec_hevc_slice_multi_if`; unlike H.264 multi, this file only supports the multi-core/LAT path and explicitly rejects pure single-core hardware in `vdec_hevc_slice_decode()`.
- Risks: `vdec_hevc_copy_pps_params()` repeats several `GET_HEVC_VDEC_PARAM()` assignments, which is harmless but noisy and easy to desynchronize. `data[2]` passed to `vpu_dec_start()` is not populated in visible code. DPB info filling uses `num_active_dpb_entries` bounds but leaves other entries as-is.
- Study notes: The pattern closely mirrors `vdec_h264_req_multi_if.c`, but HEVC syntax packing is larger and there is an extra persistent `wrap_addr` scratch buffer that must be present for core decode.
