# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_av1_req_lat_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_av1_req_lat_if.c`
- Purpose: Implements MediaTek stateless AV1 decode using a LAT/core split pipeline. It translates V4L2 AV1 controls into a large shared `vdec_av1_slice_vsi`, manages per-frame/per-slot state, allocates working buffers, drives LAT firmware (`vpu_dec_start`) and then core decode (`vpu_dec_core`) through the message queue.
- Important symbols/config: `AV1_MAX_FRAME_BUF_COUNT`, `AV1_CDF_TABLE_BUFFER_SIZE`, tile/scale constants, and the large state structs (`vdec_av1_slice_frame`, `..._slot`, `..._vsi`, `..._pfc`, `..._instance`). Key entrypoints are `vdec_av1_slice_init`, `vdec_av1_slice_lat_decode`, `vdec_av1_slice_core_decode`, and `vdec_av1_slice_get_param`.
- Dependencies: Heavy use of V4L2 stateless AV1 controls (`V4L2_CID_STATELESS_AV1_*`), MediaTek VPU helpers (`vpu_dec_*`), DMA buffer allocation/mapping, videobuf2 timestamp lookup, and the LAT/core `vdec_msg_queue`.
- Integration role: This is the AV1 backend registered as `vdec_av1_slice_lat_if`. It owns firmware VSI initialization (`cdf_table`, `iq_table`), per-resolution working buffers, reference-slot bookkeeping, and packaging of hardware-facing tile/CDF/segmentation data before firmware/hardware execution.
- Risks: Slot lifecycle looks delicate: `vdec_av1_slice_decrease_ref_count()` always clears frame info after decrement, even if the count may still be positive. Several paths trust control ordering and timestamps; bad/missing ref timestamps degrade to invalid refs. Tile buffer address packing is hardware-specific and brittle. LAT retry behavior (`-EAGAIN`/`-ENOMEM`) depends on correct UBE pointer accounting.
- Study notes: Focus on `vdec_av1_slice_setup_pfc()` for control translation, `vdec_av1_slice_setup_slot()/setup_ref()` for DPB-like state, `vdec_av1_slice_alloc_working_buffer()` for lifetime rules, and the LAT/core handoff via `vdec_av1_slice_vsi_to_remote()/from_remote()`.
