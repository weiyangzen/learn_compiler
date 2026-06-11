# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_stdu.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_stdu.c`
- Purpose: implements the Screen Target Display Unit path for vmwgfx KMS, covering CRTC/connector/encoder/plane setup, screen-target command emission, dirty tracking, and framebuffer-to-scanout update flows.
- Important symbols: `struct vmw_screen_target_display_unit`, `vmw_stdu_define_st()`, `vmw_stdu_bind_st()`, `vmw_stdu_update_st()`, `vmw_kms_stdu_readback()`, `vmw_kms_stdu_surface_dirty()`, `vmw_stdu_primary_plane_prepare_fb()`, `vmw_stdu_primary_plane_atomic_update()`, `vmw_kms_stdu_init_display()`.
- Dependencies/integration: depends on vmwgfx BO/surface/resource APIs, DRM atomic/KMS helpers, SVGA3D GB screen-target commands, vmw validation contexts, and VKMS hooks; it is the display-side consumer of guest-backed surfaces created elsewhere in vmwgfx.
- Risks/study notes: multiple update paths exist (`SAME_AS_DISPLAY`, `SEPARATE_SURFACE`, `SEPARATE_BO`) with different copy semantics; CPU blit paths depend on `cpp`/pitch math and damage merging; mode validation budgets memory with `GPU_TILE_SIZE` over-alignment, and lifecycle correctness depends on careful blank/update/destroy ordering around atomic disable/modeset.
