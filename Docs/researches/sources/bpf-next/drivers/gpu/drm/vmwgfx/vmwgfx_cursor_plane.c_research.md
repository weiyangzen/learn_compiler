# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.c

Source group: `group-001826-ab0c511ee667`
Grouped report: `Docs/researches/groups/group-001826-ab0c511ee667_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.c`
- Purpose: implements vmwgfx cursor-plane lifecycle for DRM atomic KMS, covering cursor image upload, position programming, legacy surface snooping, MOB-backed cursors, and cleanup.
- Important symbols:
  - `vmw_send_define_cursor_cmd()`: emits `SVGA_CMD_DEFINE_ALPHA_CURSOR` into the FIFO with raw ARGB cursor pixels.
  - `vmw_cursor_update_type()`: selects legacy surface snooping, guest-backed-only FIFO upload, MOB upload, or no-op based on `surface->snooper.image`, `has_mob`, and `SVGA_CAP2_CURSOR_MOB`.
  - `vmw_cursor_update_mob()`: writes `SVGAGBCursorHeader` plus image into a MOB BO and programs `SVGA_REG_CURSOR_MOBID`.
  - `vmw_cursor_mob_get()/put()/map()/unmap()/destroy()`: tiny reusable cache for cursor MOB BOs (`cursor_mobs[3]`), with size checks against `SVGA_REG_MOB_MAX_SIZE` and `SVGA_REG_CURSOR_MAX_DIMENSION`.
  - `vmw_kms_cursor_snoop()`: intercepts a surface DMA upload into a legacy cursor surface and mirrors the guest image into `srf->snooper.image`, bumping `srf->snooper.id`.
  - `vmw_cursor_plane_prepare_fb()/cleanup_fb()`: per-atomic-state pin/map/ref management for cursor backing objects.
  - `vmw_cursor_plane_atomic_check()/atomic_update()`: validates dimensions for legacy snooped cursors and performs the actual hardware update plus position move.
  - `vmw_kms_cursor_bypass_ioctl()`: updates legacy hotspot offsets through the `DRM_VMW_CURSOR_BYPASS` ioctl.
  - `vmw_cursor_snooper_create()`: allocates a 64x64 `SVGA3D_A8R8G8B8` shadow image only for non-atomic scanout legacy surfaces matching cursor format/dimensions.
- Configuration/constants:
  - Legacy snooper is hard-wired to `64x64`, `SVGA3D_A8R8G8B8`.
  - Cursor position writes branch across `SVGA_CAP2_EXTRA_REGS`, FIFO cursor bypass 3, or legacy cursor registers.
- Dependencies:
  - `vmwgfx_bo`, TTM reserve/map/unmap/pin helpers, fence submission via `vmw_execbuf_fence_commands()`, DRM atomic helpers, SVGA regs/FIFO commands, `vmw_user_object` abstraction for either BO or surface.
- Integration role:
  - This is the bridge between DRM cursor plane state and VMware SVGA cursor mechanisms, including backward-compatible legacy surfaces and newer MOB-backed cursor transport.
- Risks:
  - `vmw_cursor_plane_prepare_fb()` ignores return values from `vmw_cursor_mob_get()` and `vmw_cursor_mob_map()`, so cursor updates may silently degrade after allocation/map failures.
  - Several `ttm_bo_validate()` / reserve error paths return `-ENOMEM` unconditionally, potentially masking true failure reasons and skipping `ttm_bo_unreserve()` on validate failure.
  - `vmw_kms_cursor_snoop()` only handles a narrow DMA shape: one box, page-aligned offset, origin copies. Unsupported cases log and skip snooping, so legacy cursor reuse can desync from actual surface contents.
  - `vmw_cursor_buffer_changed()` has dead fallback comparison logic under `else if (new_bo != old_bo)` because identical condition is already handled at function entry.
- Study notes:
  - Track the two hotspot sources: `base.hotspot_*` from DRM plane state and `cursor.legacy.hotspot_*` from bypass ioctl; updates often add both.
  - Understand `vmw_user_object`: the same plane code supports either a BO-backed framebuffer or a surface-backed framebuffer.
  - The legacy path depends on surface DMA snooping to know whether the cursor image changed; the MOB/GB paths upload directly from mapped BO memory.
