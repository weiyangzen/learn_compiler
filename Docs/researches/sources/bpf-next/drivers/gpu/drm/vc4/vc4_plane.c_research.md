# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_plane.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_plane.c`
- Purpose: main HVS plane implementation, turning DRM atomic plane state into VC4/HVS display lists across HVS gen4/gen5/gen6 variants, including clipping, scaling, colorspace conversion, bandwidth/load estimation, and temporary-memory allocation.
- Important symbols/deps: `hvs_formats[]` maps DRM fourcc to HVS format/order; `vc4_plane_setup_clipping_and_scaling()`, `vc4_plane_mode_set()`, `vc6_plane_mode_set()`, `vc4_plane_allocate_lbm()`, `vc6_plane_allocate_upm()`, async update helpers, and `vc4_plane_init()` are the main integration points; heavily depends on DRM atomic helpers, DMA framebuffer helpers, and `vc4_regs.h` scaler bitfields.
- Risks/study notes: `vc4_dlist_counter_increment()` can fail allocation and return without growing `dlist`, yet `vc4_dlist_write()` still writes `dlist[idx]`; `vc4_plane_atomic_async_update()` only patches `ptr0_offset[0]`, suspicious for gen6 where plane pointers span multiple words; `vc4_lbm_channel_size()` increments `channels_scaled` using `channel` instead of loop index, which is worth auditing as a likely logic bug.
