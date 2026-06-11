# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_kms.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_kms.h`
- Purpose: central KMS/display header for vmwgfx; defines display-unit abstractions, framebuffer/atomic state wrappers, dirty/update helper closures, and cross-file KMS entry points for legacy, screen-object, and STDU paths.
- Important symbols: `struct vmw_du_update_plane` callback vtable drives plane updates in staged phases (`calc_fifo_size`, `post_prepare`, `pre_clip`, `clip`, `post_clip`); `struct vmw_kms_dirty` is the generic clip-iteration closure for dirty/readback helpers; `struct vmw_display_unit` folds `drm_crtc`, `drm_encoder`, `drm_connector`, primary plane, and cursor plane into one hardware-facing unit.
- State wrappers: `vmw_framebuffer[_surface/_bo]`, `vmw_crtc_state`, `vmw_plane_state`, `vmw_connector_state`; `vmw_plane_state` carries user object backing, BO size, pin count, CPU-blit info, and cursor state.
- Configuration/constants: `vmw_primary_plane_formats[]` limits primary scanout formats to XRGB8888/ARGB8888/RGB565/XRGB1555.
- Dependencies/integration: heavily depends on DRM atomic/KMS types and vmwgfx-private types (`vmw_private`, `vmw_user_object`, `vmw_fence_obj`, `vmw_cursor_plane`); exports prototypes used by `vmwgfx_ldu.c`, `vmwgfx_scrn.c`, and STDU code.
- Risks/study notes: API relies on strict callback contracts and shared coordinate conventions; `vmw_du_translate_to_crtc()` shows source-vs-CRTC translation is fixed-point (`src_x/src_y >> 16`), so off-by-one/space-mismatch bugs are easy here.
