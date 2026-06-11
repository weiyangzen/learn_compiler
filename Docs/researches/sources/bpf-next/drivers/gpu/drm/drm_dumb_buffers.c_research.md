# Research: sources/bpf-next/drivers/gpu/drm/drm_dumb_buffers.c

Source group: `group-001629-7dbee910200b`
Grouped report: `Docs/researches/groups/group-001629-7dbee910200b_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_dumb_buffers.c`

- **Purpose:** Implements the generic DRM “dumb buffer” API used by simple userspace/KMS clients to allocate scanout-capable buffers without driver-specific allocation ioctls.
- **Important symbols/configuration:**
  - Size helpers: `drm_mode_align_dumb()` and exported `drm_mode_size_dumb()`.
  - IOCTL backends: `drm_mode_create_dumb()`, `drm_mode_create_dumb_ioctl()`, `drm_mode_mmap_dumb_ioctl()`, `drm_mode_destroy_dumb()`, `drm_mode_destroy_dumb_ioctl()`.
  - Driver hooks: requires `dev->driver->dumb_create`; optionally uses `dev->driver->dumb_map_offset`, otherwise falls back to `drm_gem_dumb_map_offset()`. Destroy goes through GEM handle deletion unless a non-GEM driver overrides elsewhere.
  - Format sizing uses `drm_driver_color_mode_format()`, `drm_format_info()`, and `drm_format_info_min_pitch()`, with compatibility fallbacks for legacy/odd `bpp` values.
- **Dependencies:** DRM mode structs (`drm_mode_create_dumb`, `drm_mode_map_dumb`, `drm_mode_destroy_dumb`), FourCC/format metadata, GEM handle/map helpers, core driver feature tables, and kernel overflow/alignment helpers (`check_mul_overflow`, `ALIGN`, `PAGE_ALIGN`, `DIV_ROUND_UP`).
- **Integration role:** This file sits between generic dumb-buffer UAPI and per-driver backing-store allocation. It validates user input, computes safe pitch/size defaults, normalizes outputs, and then dispatches to driver/GEM-specific object creation and mmap offset setup.
- **Risks / sharp edges:**
  - Dumb buffers are intentionally limited to simple scanout/storage; comments explicitly warn they are not suitable as a generic GPU-acceleration allocation API.
  - Compatibility behavior for unknown `bpp` values guesses sizes instead of rejecting them; that preserves old userspace but can over-allocate.
  - The legacy overflow checks in `drm_mode_create_dumb()` are 32-bit oriented and conservative; drivers still need to validate their own hardware constraints.
  - `drm_mode_align_dumb()` rejects non-page-aligned `hw_size_align`, so drivers with unusual alignment rules must fit within that constraint.
- **Study notes:**
  - `drm_mode_size_dumb()` is the main reusable helper for drivers: it converts color mode or fallback `bpp` into pitch/size and then enforces hardware/page alignment.
  - The ioctl wrappers deliberately zero output fields on error, both before driver entry and after failure, to avoid leaking stale userspace input or uninitialized driver outputs.
  - The mmap path is purely about establishing an offset in DRM’s address space; actual buffer object lifetime remains tied to the GEM handle returned by `dumb_create`.
