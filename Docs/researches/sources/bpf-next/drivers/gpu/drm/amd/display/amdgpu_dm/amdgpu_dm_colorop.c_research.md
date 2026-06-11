# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_colorop.c

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_colorop.c`
- Purpose: declares which DRM colorops AMD DM supports and builds the default per-plane color pipeline object graph exposed to userspace.
- Important symbols: `amdgpu_dm_supported_degam_tfs`, `amdgpu_dm_supported_shaper_tfs`, and `amdgpu_dm_supported_blnd_tfs` are exported bitmasks of accepted 1D curve types. `amdgpu_dm_initialize_default_pipeline()` allocates and links the pipeline.
- Pipeline shape: always creates `degamma 1D curve -> multiplier -> 3x4 CTM`; if hardware reports 3D LUT capability, it inserts `shaper 1D curve -> shaper 1D LUT -> 3D LUT`; it always ends with `blend 1D curve -> blend 1D LUT`. The first colorop ID becomes the enum value placed in `list->type`, and `list->name` is `"Color Pipeline <id>"`.
- Dependencies: relies on DRM colorop constructor helpers (`drm_plane_colorop_curve_1d_init`, `_mult_init`, `_ctm_3x4_init`, `_curve_1d_lut_init`, `_3dlut_init`) and DC capability flags (`adev->dm.dc->caps.color.dpp.hw_3d_lut` / `mpc.preblend`).
- Integration role: this file defines the exact order that `amdgpu_dm_color.c` later assumes when walking `plane_state->color_pipeline`; the parser there is order-sensitive and advances with `colorop->next`.
- Risks and study notes: the implementation is brittle to pipeline-order changes because the consumer side hardcodes traversal order. Error cleanup calls `drm_colorop_pipeline_destroy(dev)` globally, so initialization failure can have wider effects than local object cleanup. `MAX_COLOR_PIPELINE_OPS` is fixed at 10, leaving little slack for future expansion.
