# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_hw_av1_dec.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_hw_av1_dec.c`
Purpose: full AV1 stateless decode driver for Rockchip VPU981, including context allocation, reference tracking, segmentation, loop filter/CDEF/LR/superres/film grain setup, probability-table management, input/output buffer programming, and optional post-processing.

Important symbols/configuration: `rockchip_vpu981_av1_dec_init()/exit()` allocate/free coherent buffers for global motion models, tile metadata, film grain, probability tables, tile sync, and per-tile filter/restoration columns. `rockchip_vpu981_av1_dec_prepare_run()` fetches AV1 V4L2 controls and resizes tile-column buffers. Reference management is handled by `rockchip_vpu981_av1_dec_frame_ref()`, `*_clean_refs()`, `rockchip_vpu981_get_frame_index()`, and order-hint helpers. Programming helpers include `*_set_global_model`, `*_set_tile_info`, `*_set_reference_frames`, `*_set_segmentation`, `*_set_loopfilter`, `*_set_picture_dimensions`, `*_set_cdef`, `*_set_lr`, `*_set_fgs`, `*_set_prob`, and buffer setters. `rockchip_vpu981_av1_dec_run()` sequences all of that, programs decode/timeout/bus knobs, and asserts `av1_dec_e`. Postproc hooks configure output expansion from internal tiled/half-res style buffers to linear NV12/NV15/P010.

Dependencies/integration: tightly coupled to V4L2 AV1 stateless controls, `hantro_av1_dec_hw_ctx`, `hantro_decoded_buffer` AV1 offsets, helper routines like `rockchip_av1_set_default_cdfs()`, `rockchip_av1_get/store_cdfs()`, film-grain generation helpers, `hantro_reg_write()`, and VPU981 register descriptors from `rockchip_vpu981_regs.h`. Registered as the only codec on `rk3588_vpu981_variant`.

Risks/study notes: this is the most stateful file in the set. Reference bookkeeping and timestamp-based reuse are correctness-critical. Several large subsystems have hidden assumptions: superres math, temporal MV candidate selection, segmentation state reuse via MV buffer, and film grain temporary allocations with a warning-only fallback path. Error unwinding in `init()` returns early without freeing already allocated coherent buffers, so lifetime depends on external teardown discipline.
