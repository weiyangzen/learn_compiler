# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_scrn.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_scrn.c`
- Purpose: implements Screen Object display units (SOU), including KMS object setup, scanout BO management, dirty blits, and readback.
- Important symbols: `struct vmw_screen_object_unit` adds backing BO state and a `defined` flag to `vmw_display_unit`; `vmw_sou_fifo_create()` / `vmw_sou_fifo_destroy()` manage `SVGA_CMD_DEFINE_SCREEN` / `DESTROY_SCREEN`.
- Plane/update flow: primary-plane `prepare_fb` allocates or reuses a pinned VRAM BO sized to CRTC dimensions; atomic update blits either from BO-backed framebuffers (`BLIT_GMRFB_TO_SCREEN`) or surface-backed framebuffers (`SVGA_3D_CMD_BLIT_SURFACE_TO_SCREEN`) through `vmw_du_helper_plane_update()`.
- Dirty/readback helpers: `vmw_kms_sou_do_surface_dirty()`, `vmw_kms_sou_do_bo_dirty()`, and `vmw_kms_sou_readback()` build clip commands via `vmw_kms_dirty` callbacks after validating source surface/BO state.
- Dependencies/integration: uses KMS abstractions from `vmwgfx_kms.h`, VKMS atomic/vblank hooks, validation context helpers, overlay pause/resume around backing-store allocation, and SVGA screen-object/FIFO commands.
- Risks/study notes: SOU assumes 32bpp scanout backing (`*4` size/pitch math); GUI placement comes from connector state; screen destruction does a forced sync via `vmw_fallback_wait()`, so error handling here affects modeset robustness.
