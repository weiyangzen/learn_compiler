# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmw_surface_cache.h

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmw_surface_cache.h`
- Purpose: inline math helpers for VMware surface layout, serialized sizes, mip geometry, and dirty-tracking location mapping.
- Important symbols:
  - format helpers: `vmw_surface_get_desc()`, `vmw_surface_is_*_screen_target_format()`.
  - sizing helpers: `vmw_surface_get_mip_size()`, `vmw_surface_get_image_buffer_size()`, `vmw_surface_get_serialized_size[_extended]()`, `vmw_surface_get_pixel_offset()`, `vmw_surface_get_image_offset()`.
  - cache structs: `vmw_surface_mip`, `vmw_surface_cache`, `vmw_surface_loc`.
  - dirty-tracking/layout helpers: `vmw_surface_setup_cache()`, `vmw_surface_get_loc()`, `vmw_surface_inc_loc()`, `vmw_surface_min_loc()/max_loc()`.
  - overflow handling: `clamped_umul32()` saturates to `U32_MAX`.
- Dependencies: `SVGA3dSurfaceDesc`, `g_SVGA3dSurfaceDescs`, `drm_vmw_size`, SVGA3D block/format definitions, kernel rounding macros.
- Integration role: pure header-only utility layer for surface serialization and backing-store dirty-region calculations; likely consumed by surface/resource code outside this excerpt.
- Risks:
  - `vmw_surface_get_serialized_size()` accumulates into `u32` without per-step saturation, unlike some helpers.
  - `vmw_surface_setup_cache()` rejects zero-derived row/image/sheet sizes via `-EINVAL`; malformed dimensions bubble up quickly.
  - planar vs non-planar paths differ materially; callers must use descriptor metadata correctly.
- Study notes: `vmw_surface_get_loc()` and `vmw_surface_inc_loc()` encode the backing-store-byte-offset to `(sheet, subresource, x/y/z)` mapping used for dirty tracking.
