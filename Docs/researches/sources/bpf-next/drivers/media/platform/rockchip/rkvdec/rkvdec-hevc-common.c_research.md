# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.c

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.c`
- Purpose: common HEVC helpers for tile layout derivation, scaling-list translation/caching, short/long-term RPS construction, reference buffer lookup, format sizing, image-format selection, and per-run control extraction.
- Important symbols: `compute_tiles_uniform()` / `compute_tiles_non_uniform()` derive tile widths/heights; `translate_scaling_list()` builds the hardware’s custom scaling-factor layout; `rkvdec_hevc_assemble_hw_scaling_list()` caches converted matrices; `st_ref_pic_set_prediction()` and `st_ref_pic_set_calculate()` implement HEVC short-term RPS derivation rules; `rkvdec_hevc_assemble_hw_rps()` combines ST/LT RPS; `get_ref_buf()` resolves DPB entries to buffers with destination fallback.
- Dependencies: HEVC V4L2 controls, shared decoder/variant ops, vb2/mem2mem, and packed RPS/scaling structs from [`rkvdec-hevc-common.h`].
- Integration role: feeds [`rkvdec-hevc.c`] with hardware-ready scaling and RPS data while isolating most spec arithmetic from the backend register code.
- Risks: `rkvdec_hevc_prepare_hw_st_rps()` allocates `calculated_rps_st_sets` with `kzalloc()` but does not check for allocation failure before use; its `memcmp()`/`memcpy()` cache logic uses `sizeof(struct v4l2_ctrl_hevc_ext_sps_st_rps)`, which only covers one element even though the code processes an array of sets.
- Study notes: the scaling conversion depends on `variant->ops->flatten_matrices()`, so matrix byte order is variant-specific; the ST-RPS helpers closely mirror HEVC spec equations 7-59 through 7-71.
