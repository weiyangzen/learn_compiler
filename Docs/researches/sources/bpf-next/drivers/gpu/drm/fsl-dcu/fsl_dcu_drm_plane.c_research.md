# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_plane.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_plane.c`
Purpose: DCU primary-plane implementation that validates pixel formats and programs per-layer descriptor registers. Important symbols: `fsl_dcu_drm_plane_index()` reverses DRM plane index into hardware layer order, atomic helpers write `DCU_CTRLDESCLN()` registers, format mapping to `FSL_DCU_*`, `fsl_dcu_drm_init_planes()` zeroes hardware state, and `fsl_dcu_drm_primary_create_plane()` registers the universal primary plane. Dependencies/integration: depends on DMA GEM framebuffer helpers and `soc` metadata from `fsl_dcu_drm_device`; risks/study notes: atomic update ignores source cropping/scaling and stride, uses `plane->state->fb` instead of `new_state->fb`, string-compares SoC name for LS1021A-specific register 10, and disable/update paths do raw regmap operations without visible locking.
