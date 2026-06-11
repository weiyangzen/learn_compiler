## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_av1_req_lat_if.c`
- Purpose: Implements MediaTek stateless AV1 decode using a LAT/core split pipeline. It translates V4L2 AV1 controls into a large shared `vdec_av1_slice_vsi`, manages per-frame/per-slot state, allocates working buffers, drives LAT firmware (`vpu_dec_start`) and then core decode (`vpu_dec_core`) through the message queue.
- Important symbols/config: `AV1_MAX_FRAME_BUF_COUNT`, `AV1_CDF_TABLE_BUFFER_SIZE`, tile/scale constants, and the large state structs (`vdec_av1_slice_frame`, `..._slot`, `..._vsi`, `..._pfc`, `..._instance`). Key entrypoints are `vdec_av1_slice_init`, `vdec_av1_slice_lat_decode`, `vdec_av1_slice_core_decode`, and `vdec_av1_slice_get_param`.
- Dependencies: Heavy use of V4L2 stateless AV1 controls (`V4L2_CID_STATELESS_AV1_*`), MediaTek VPU helpers (`vpu_dec_*`), DMA buffer allocation/mapping, videobuf2 timestamp lookup, and the LAT/core `vdec_msg_queue`.
- Integration role: This is the AV1 backend registered as `vdec_av1_slice_lat_if`. It owns firmware VSI initialization (`cdf_table`, `iq_table`), per-resolution working buffers, reference-slot bookkeeping, and packaging of hardware-facing tile/CDF/segmentation data before firmware/hardware execution.
- Risks: Slot lifecycle looks delicate: `vdec_av1_slice_decrease_ref_count()` always clears frame info after decrement, even if the count may still be positive. Several paths trust control ordering and timestamps; bad/missing ref timestamps degrade to invalid refs. Tile buffer address packing is hardware-specific and brittle. LAT retry behavior (`-EAGAIN`/`-ENOMEM`) depends on correct UBE pointer accounting.
- Study notes: Focus on `vdec_av1_slice_setup_pfc()` for control translation, `vdec_av1_slice_setup_slot()/setup_ref()` for DPB-like state, `vdec_av1_slice_alloc_working_buffer()` for lifetime rules, and the LAT/core handoff via `vdec_av1_slice_vsi_to_remote()/from_remote()`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_if.c`
- Purpose: Legacy/non-request H.264 decoder path. It parses Annex B start codes, optionally copies PPS NAL data into a header buffer, submits decode metadata to firmware, and manages free/display frame rings exposed by firmware.
- Important symbols/config: NAL constants (`NAL_NON_IDR_SLICE`, `NAL_IDR_SLICE`, `NAL_H264_PPS`), buffer sizes (`BUF_PREDICTION_SZ`, `H264_MAX_FB_NUM`, `HDR_PARSING_BUF_SZ`), shared structs (`vdec_h264_vsi`, `vdec_h264_dec_info`, `h264_ring_fb_list`), and entrypoints `vdec_h264_init/decode/get_param/deinit`.
- Dependencies: Uses `vpu_dec_init/start/end/reset`, MediaTek DMA allocators for prediction and MV buffers, V4L2 mem2mem buffer queues, and interrupt wait (`mtk_vcodec_wait_for_done_ctx`).
- Integration role: Registered as `vdec_h264_if`; it is the simpler firmware-driven H.264 path where firmware owns most decode state and returns pic/crop/DPB info plus free/display buffers through shared ring lists.
- Risks: `get_mv_buf_size()` truncates by macroblock units with plain division; unusual non-multiple-of-16 sizes rely on firmware/pic info alignment. Only PPS NAL payload is copied to `hdr_buf`; malformed start codes immediately fail. Ring-buffer corruption is guarded only by basic index/count validation.
- Study notes: Compare this with the request-based files: this file keeps more decode semantics inside firmware and exposes host-side frame-buffer recycling through `list_free`/`list_disp`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.c`
- Purpose: Shared helpers for stateless/request-based H.264 decoders. It converts V4L2 H.264 controls into MediaTek firmware-facing structs, builds DPB metadata, and normalizes DPB slot reuse.
- Important symbols/config: Macro helpers `GET_MTK_VDEC_FLAG` and `GET_MTK_VDEC_PARAM`; conversion functions such as `mtk_vdec_h264_copy_sps_params`, `...copy_pps_params`, `...copy_slice_hd_params`, `...copy_decode_params`; DPB utilities `mtk_vdec_h264_fill_dpb_info` and `mtk_vdec_h264_update_dpb`.
- Dependencies: V4L2 H.264 stateless control types, videobuf2 timestamp lookup, DMA-contig plane address lookup, and Linux bitmaps (`DECLARE_BITMAP`, `for_each_set_bit`, `find_first_zero_bit`).
- Integration role: Centralizes format translation so both single-stage and LAT/core H.264 request decoders can share the same control-copying and DPB-mapping logic.
- Risks: DPB matching uses only top/bottom POC equality in `mtk_vdec_h264_dpb_entry_match()`, so duplicates or ambiguous POC reuse could confuse slot reuse. `mtk_vdec_h264_fill_dpb_info()` logs invalid references but does not fully sanitize every output slot after a failed lookup.
- Study notes: `mtk_vdec_h264_update_dpb()` is the most protocol-heavy routine here; it preserves slot identity across frames by matching existing and new DPB entries instead of blindly replacing the array.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.h`
- Purpose: Declares the shared H.264 request-decoder ABI between common helpers and the request-based decoder implementations.
- Important symbols/config: Shared constants (`BUF_PREDICTION_SZ`, `H264_MAX_MV_NUM`, `HW_MB_STORE_SZ`), firmware-facing structs (`mtk_h264_sps_param`, `mtk_h264_pps_param`, `mtk_h264_slice_hd_param`, `slice_api_h264_decode_param`, `mtk_h264_dpb_info`, `h264_fb`), and helper prototypes.
- Dependencies: Pulls in V4L2 H.264 headers, mem2mem, DMA-contig, and MediaTek decoder-driver types from `mtk_vcodec_dec_drv.h`.
- Integration role: Defines the exact layout copied into shared VSI memory by `vdec_h264_req_if.c` and `vdec_h264_req_multi_if.c`; this is effectively the host/firmware contract visible in this subset.
- Risks: Struct layout stability matters. There are explicit reserved fields and packed-style primitive choices, but no compile-time layout assertions here. Any firmware mismatch would be hard to detect from this file alone.
- Study notes: This header is the quickest map of what the firmware expects for H.264 stateless decode: SPS/PPS/slice, scaling matrices, DPB entries, ref lists, and MV sizing helper.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_if.c`
- Purpose: Request-based H.264 decode path for a simpler single-stage firmware flow. It gathers V4L2 stateless controls, builds ref lists/DPB info locally, copies everything into a local VSI mirror, and runs one firmware decode per frame.
- Important symbols/config: Local decode aggregate `mtk_h264_dec_slice_param`, local/shared `vdec_h264_vsi`, instance state `vdec_h264_slice_inst`, and control-loading helper `get_vdec_decode_parameters()`.
- Dependencies: Uses helpers from `vdec_h264_req_common.h`, V4L2 H.264 reflist builder APIs, `vpu_dec_*`, videobuf2 DMA address lookup, and mem2mem metadata copying.
- Integration role: Registered as `vdec_h264_slice_if`; it looks like the stateless H.264 implementation used when firmware consumes a whole frame’s syntax state directly rather than via LAT/core transcoding.
- Risks: Resolution-change signaling is local-state driven (`vsi_ctx.dec.resolution_changed/realloc_mv_buf`) and then partially suppressed by setting `*res_chg = false` after reallocation. This can make flow subtle for callers. `dec.cap_num_planes` is filled from current queue config, so plane mismatch bugs would propagate directly into firmware-visible state.
- Study notes: The host-side work is mostly in `get_vdec_decode_parameters()`; the actual decode path is short because most semantics are already baked into `vsi_ctx.h264_slice_params`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_multi_if.c`
- Purpose: More advanced H.264 stateless decoder supporting both LAT/core split and single-core modes, with two VSI layouts (`vsi` and `vsi_ext`) selected by hardware capability.
- Important symbols/config: Error enum `vdec_h264_core_dec_err_type`, share object `vdec_h264_slice_share_info`, dual VSI families (`vdec_h264_slice_vsi`, `..._ext`), and dispatch function pointer `inst->decode` chosen in `vdec_h264_slice_init()`.
- Dependencies: Shared H.264 request helpers, V4L2 reflist builder APIs, MediaTek LAT/core message queue, firmware interface (`vpu_dec_start/core/core_end`), capability probes (`IS_VDEC_SUPPORT_EXT`, `IS_VDEC_INNER_RACING`), and device-tree compatibility checks in `vdec_h264_insert_startcode()`.
- Integration role: This is the flexible H.264 backend for newer hardware. It can do pure single-core decode or LAT/core decode, and has separate codepaths for extended firmware ABI versus older ABI.
- Risks: `data[2]` is passed to `vpu_dec_start()` in multiple paths without obvious initialization in this visible code; correctness depends on firmware ignoring it or on hidden conventions. The MT8192/MT8195 start-code padding workaround mutates the bitstream buffer in place. Field decoding is explicitly rejected and latched via `is_field_bitstream`.
- Study notes: The file’s main design point is capability-based branching. Read `vdec_h264_slice_init()` first, then only the selected decode path (`single`, `lat`, `ext`, or non-`ext`) to avoid getting lost in duplicated logic.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_hevc_req_multi_if.c`
- Purpose: Stateless HEVC decoder using a LAT/core split pipeline. It translates V4L2 HEVC controls into firmware-facing SPS/PPS/scaling/decode-param structs, allocates MV and wrap buffers, and coordinates LAT/core execution through the message queue.
- Important symbols/config: `VDEC_HEVC_WRAP_SZ`, `HEVC_MAX_MV_NUM`, conversion macros `GET_HEVC_VDEC_FLAG/PARAM`, HEVC syntax structs (`mtk_hevc_sps_param`, `mtk_hevc_pps_param`, `mtk_hevc_slice_header_param`, `slice_api_hevc_decode_param`), shared VSI `vdec_hevc_slice_vsi`, and share object `vdec_hevc_slice_share_info`.
- Dependencies: V4L2 HEVC stateless controls, MediaTek VPU and LAT/core queue helpers, DMA buffer allocation, and capture-buffer timestamp/address resolution via videobuf2.
- Integration role: Registered as `vdec_hevc_slice_multi_if`; unlike H.264 multi, this file only supports the multi-core/LAT path and explicitly rejects pure single-core hardware in `vdec_hevc_slice_decode()`.
- Risks: `vdec_hevc_copy_pps_params()` repeats several `GET_HEVC_VDEC_PARAM()` assignments, which is harmless but noisy and easy to desynchronize. `data[2]` passed to `vpu_dec_start()` is not populated in visible code. DPB info filling uses `num_active_dpb_entries` bounds but leaves other entries as-is.
- Study notes: The pattern closely mirrors `vdec_h264_req_multi_if.c`, but HEVC syntax packing is larger and there is an extra persistent `wrap_addr` scratch buffer that must be present for core decode.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_if.c`
- Purpose: Legacy VP8 decoder with substantial host-side hardware register interaction. It manages segmentation data and coefficient tables directly through mapped VDEC registers in addition to using VPU control calls.
- Important symbols/config: Register offsets (`VP8_SEGID_DRAM_ADDR`, `VP8_HW_VLD_ADDR`, etc.), work-buffer/table sizes, shared `vdec_vp8_vsi`, hardware register bundle `vdec_vp8_hw_reg_base`, and list-managed frame-buffer state in `vdec_vp8_inst`.
- Dependencies: MediaTek VPU calls, direct register I/O (`readl`/`writel`), VDEC register-base helpers, DMA working buffer allocation, and custom free/display/use frame-buffer lists.
- Integration role: Registered as `vdec_vp8_if`; this path is more hardware-coupled than the later request-based decoders and maintains its own decoded/display/free FB bookkeeping instead of leaning on stateless control metadata.
- Risks: Direct register poking and table serialization (`store_dec_table`, `load_dec_table`, segmentation read/write) are hardware-fragile. Frame-buffer list management assumes an available node exists before `list_first_entry()`. Flush/reset behavior moves all in-use buffers to free without extra validation.
- Study notes: The unique parts are `enable_hw_rw_function()` and the segmentation/dec-table save-restore flow around `vpu_dec_start/end`; those explain why this decoder is more complex than H.264 legacy.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_req_if.c`
- Purpose: Stateless/request-based VP8 decoder. It allocates VP8-specific working buffers, extracts references from `V4L2_CID_STATELESS_VP8_FRAME`, fills a compact VSI, and performs one decode per frame.
- Important symbols/config: Working-buffer sizes (`VP8_SEG_ID_SZ`, `VP8_PP_WRAPY_SZ`, `VP8_PP_WRAPC_SZ`, `VP8_VLD_PRED_SZ`), decode info structs (`vdec_vp8_slice_info`, `vdec_vp8_slice_dpb_info`, `vdec_vp8_slice_vsi`), and helpers `vdec_vp8_slice_get_ref_by_ts()` / `vdec_vp8_slice_get_decode_parameters()`.
- Dependencies: V4L2 stateless VP8 frame control, videobuf2 capture-buffer lookup by timestamp, MediaTek VPU start/end/get_param, DMA allocators, and mem2mem metadata propagation.
- Integration role: Registered as `vdec_vp8_slice_if`; it is the modern stateless VP8 backend, much simpler than `vdec_vp8_if.c` because firmware/hardware now consume preallocated scratch buffers and frame-header state from shared memory.
- Risks: `frame_header_type` is derived as `frame_header->flags >> 1`, which is a very raw encoding dependency. Missing references on non-key frames are logged but tolerated by zeroing `reference_flag`. No crop info is returned beyond a debug message.
- Study notes: Compare this file with legacy VP8: almost all host-managed register logic disappeared, replaced by control extraction and scratch-buffer setup.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_if.c`
- Purpose: Legacy VP9 decoder with host-side management of superframes, reference-counted frame buffers, segmentation/MV work buffers, and resolution-driven buffer reallocation.
- Important symbols/config: Superframe limits (`VP9_MAX_SUPER_FRAMES_NUM`, `VP9_SUPER_FRAME_BS_SZ`), DPB/reference constants, the large shared `vdec_vp9_vsi`, and list/refcount structures (`vp9_ref_cnt_buf`, `vp9_ref_buf`, `vp9_sf_ref_fb`).
- Dependencies: MediaTek VPU interface, DMA alloc/free for instance/work/reference buffers, interrupt wait, and host-managed FB lists for display/free/reference states.
- Integration role: Registered as `vdec_vp9_if`; it bridges firmware parsing/output with host-side lifetime management for DPB and superframe sub-frame buffers.
- Risks: Complex lifetime logic spans normal CAPTURE buffers and dynamically allocated superframe reference buffers; refcount bugs would leak or prematurely recycle buffers. `validate_vsi_array_indexes()` only checks a few firmware-provided indexes. The decode loop mutates the input bitstream buffer for superframe sub-frame slicing.
- Study notes: The core model is: VPU parses/updates `vsi`, host allocates/recycles buffers based on `refresh_frm_flags`, `new_fb_idx`, and superframe metadata, then loops until all sub-frames are drained. The most important routines are `vp9_alloc_work_buf()`, `vp9_swap_frm_bufs()`, and `vp9_decode_end_proc()`.
