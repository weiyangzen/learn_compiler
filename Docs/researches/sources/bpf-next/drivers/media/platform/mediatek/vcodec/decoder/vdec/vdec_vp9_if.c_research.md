# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_if.c

Source group: `group-002189-7ddc90036061`
Grouped report: `Docs/researches/groups/group-002189-7ddc90036061_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_if.c`
- Purpose: Legacy VP9 decoder with host-side management of superframes, reference-counted frame buffers, segmentation/MV work buffers, and resolution-driven buffer reallocation.
- Important symbols/config: Superframe limits (`VP9_MAX_SUPER_FRAMES_NUM`, `VP9_SUPER_FRAME_BS_SZ`), DPB/reference constants, the large shared `vdec_vp9_vsi`, and list/refcount structures (`vp9_ref_cnt_buf`, `vp9_ref_buf`, `vp9_sf_ref_fb`).
- Dependencies: MediaTek VPU interface, DMA alloc/free for instance/work/reference buffers, interrupt wait, and host-managed FB lists for display/free/reference states.
- Integration role: Registered as `vdec_vp9_if`; it bridges firmware parsing/output with host-side lifetime management for DPB and superframe sub-frame buffers.
- Risks: Complex lifetime logic spans normal CAPTURE buffers and dynamically allocated superframe reference buffers; refcount bugs would leak or prematurely recycle buffers. `validate_vsi_array_indexes()` only checks a few firmware-provided indexes. The decode loop mutates the input bitstream buffer for superframe sub-frame slicing.
- Study notes: The core model is: VPU parses/updates `vsi`, host allocates/recycles buffers based on `refresh_frm_flags`, `new_fb_idx`, and superframe metadata, then loops until all sub-frames are drained. The most important routines are `vp9_alloc_work_buf()`, `vp9_swap_frm_bufs()`, and `vp9_decode_end_proc()`.
