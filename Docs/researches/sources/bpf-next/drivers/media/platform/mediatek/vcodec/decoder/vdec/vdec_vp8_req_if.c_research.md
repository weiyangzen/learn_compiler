# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_req_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_req_if.c`
- Purpose: Stateless/request-based VP8 decoder. It allocates VP8-specific working buffers, extracts references from `V4L2_CID_STATELESS_VP8_FRAME`, fills a compact VSI, and performs one decode per frame.
- Important symbols/config: Working-buffer sizes (`VP8_SEG_ID_SZ`, `VP8_PP_WRAPY_SZ`, `VP8_PP_WRAPC_SZ`, `VP8_VLD_PRED_SZ`), decode info structs (`vdec_vp8_slice_info`, `vdec_vp8_slice_dpb_info`, `vdec_vp8_slice_vsi`), and helpers `vdec_vp8_slice_get_ref_by_ts()` / `vdec_vp8_slice_get_decode_parameters()`.
- Dependencies: V4L2 stateless VP8 frame control, videobuf2 capture-buffer lookup by timestamp, MediaTek VPU start/end/get_param, DMA allocators, and mem2mem metadata propagation.
- Integration role: Registered as `vdec_vp8_slice_if`; it is the modern stateless VP8 backend, much simpler than `vdec_vp8_if.c` because firmware/hardware now consume preallocated scratch buffers and frame-header state from shared memory.
- Risks: `frame_header_type` is derived as `frame_header->flags >> 1`, which is a very raw encoding dependency. Missing references on non-key frames are logged but tolerated by zeroing `reference_flag`. No crop info is returned beyond a debug message.
- Study notes: Compare this file with legacy VP8: almost all host-managed register logic disappeared, replaced by control extraction and scratch-buffer setup.
