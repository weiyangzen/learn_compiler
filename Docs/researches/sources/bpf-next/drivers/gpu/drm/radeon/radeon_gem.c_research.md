# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_gem.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_gem.c`
- Purpose: GEM/TTM object lifecycle, mmap fault handling, dumb buffers, userptr, tiling/domain ioctls, GEM info/busy/wait operations, and VM address-space mapping ioctls.
- Important symbols/configuration: `radeon_gem_object_create()`, `radeon_gem_fault()`, object funcs `radeon_gem_object_funcs`, IOCTL handlers `radeon_gem_info/create/userptr/set_domain/mmap/busy/wait_idle/set_tiling/get_tiling/va/op`, helpers `radeon_align_pitch()` and `radeon_mode_dumb_create()`.
- Dependencies: DRM GEM + GEM-TTM helpers, TTM BO validation and mmap, DMA-resv, Radeon VM/BO helpers, MMU notifier registration for userptr, PRIME export hooks, and `exclusive_lock`/`pm.mclk_lock`.
- Integration role: This is the main user-facing memory-management API behind Radeon KMS ioctls. It allocates BOs, exposes handles/mmap offsets, tracks objects in `rdev->gem.objects`, and connects per-file VMs to BO virtual addresses on newer hardware.
- Risks: Userptr path is heavily constrained and rejects unsafe flag combinations. Some failures are translated through `radeon_gem_handle_lockup()` into reset attempts. `radeon_gem_busy_ioctl()` dereferences `robj->tbo.resource` via `READ_ONCE`; if debugging crashes, resource lifetime assumptions are worth checking.
- Study notes: Separate “BO creation/placement” from “per-file VM mapping”. The VM side only activates for Cayman+ with working acceleration; that gate explains why older hardware can ignore VA open/close logic entirely.
