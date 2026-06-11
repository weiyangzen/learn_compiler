# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.c`
- Purpose: virtual KMS support for vmwgfx, including synthetic vblank generation and CRC capture over screen-target surfaces.
- Important symbols: `vmw_vkms_init()/cleanup()`, `vmw_vkms_enable_vblank()/disable_vblank()`, `vmw_vkms_crtc_atomic_*()`, `vmw_vkms_set_crc_source()`, `vmw_vkms_set_crc_surface()`, `vmw_vkms_modeset_lock*()`, `crc_generate_worker()`, `vmw_vkms_vblank_simulate()`.
- Dependencies/integration: depends on vmwgfx surface/BO APIs, DRM vblank/CRC helpers, `guestinfo.vmwgfx.vkms_enable`, hrtimers, and an ordered workqueue; STDU flush code plugs CRC surface updates into this path.
- Risks/study notes: synchronization is intentionally lockless-ish via `atomic_lock` because modesets can sleep while vblank callbacks cannot; races between timer and worker are handled via `crc_pending`/frame ranges. `vmw_surface_sync()` forces readback completion before CRC computation, so fence/wait failures directly affect CRC validity.
