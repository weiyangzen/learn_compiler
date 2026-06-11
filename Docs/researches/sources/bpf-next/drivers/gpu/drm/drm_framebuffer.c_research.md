# Research: sources/bpf-next/drivers/gpu/drm/drm_framebuffer.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_framebuffer.c`
- Purpose: DRM core framebuffer object implementation and KMS framebuffer ioctls: create, query, dirty, close, remove, and lifetime management.
- Important symbols:
  - Validation/creation: `drm_mode_addfb()`, `drm_mode_addfb2()`, `drm_internal_framebuffer_create()`, `framebuffer_check()`.
  - Query/removal: `drm_mode_getfb()`, `drm_mode_getfb2_ioctl()`, `drm_mode_rmfb()`, `drm_mode_closefb_ioctl()`, `drm_mode_dirtyfb_ioctl()`.
  - Lifetime/core object ops: `drm_framebuffer_init()`, `lookup()`, `cleanup()`, `remove()`, `free()`, `unregister_private()`, `drm_fb_release()`.
  - Removal internals: `atomic_remove_fb()` and `legacy_remove_fb()` clear active plane/CRTC usage before dropping refs.
- Dependencies: DRM mode object infrastructure, GEM handle creation/deletion, mode-config limits/quirks, atomic state machinery, legacy modeset helpers, userspace copy helpers.
- Integration role: this is the user-visible framebuffer ABI layer between addfb/getfb/rmfb ioctls and driver `fb_create` / framebuffer function callbacks.
- Risks:
  - Validation is strict around pitch/offset/modifier/unused-plane fields; callers must honor block-based formats and same-modifier-per-plane rules.
  - `drm_mode_rmfb()` may need asynchronous work-stack cleanup when active references remain.
  - GETFB/GETFB2 deliberately hide handles from non-master/non-root callers; security-sensitive ABI behavior lives here.
  - `drm_framebuffer_remove()` explicitly notes userspace can race and recreate usage after cleanup, yielding active fb usage with `fb-id == 0`.
- Study notes: handle references for framebuffer planes are tracked via `DRM_FRAMEBUFFER_HAS_HANDLE_REF(i)` internal flags, so framebuffer init/cleanup participates in GEM handle lifetime as well as framebuffer refcounting.
