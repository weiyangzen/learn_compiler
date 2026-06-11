# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_surface.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_surface.c`
- Purpose: main vmwgfx surface implementation for both legacy and guest-backed surfaces, including user IOCTL create/reference/destroy flows, surface command encoding, dirty tracking, coherent backups, and dumb-buffer creation on top of GB surfaces.
- Important symbols: `struct vmw_user_surface`, `struct vmw_surface_dirty`, `vmw_surface_define_ioctl()`, `vmw_gb_surface_define_internal()`, `vmw_gb_surface_reference_internal()`, `vmw_gb_surface_define()`, `vmw_gb_surface_create()/bind()/unbind()/destroy()`, `vmw_surface_dirty_*()`, `vmw_dumb_create()`.
- Dependencies/integration: central dependency hub for vmwgfx BO/resource code, cursor snooping, view cleanup (`vmwgfx_so.h`), binding scrub, TTM prime/base-object handling, SVGA3D surface ABI, and DRM dumb-buffer/GEM helpers.
- Risks/study notes: this file mixes UAPI validation, host command emission, backup-buffer management, and dirty-region math; key invariants are surface format/size validation, accurate `guest_memory_size`, correct resource ID lifetime, and proper cleanup of view/binding lists before GB destroy. The dirty tracker differentiates texture vs buffer surfaces and changes protocol depending on SM4 support (`DX_UPDATE_SUBRESOURCE` vs `UPDATE_GB_IMAGE`).
