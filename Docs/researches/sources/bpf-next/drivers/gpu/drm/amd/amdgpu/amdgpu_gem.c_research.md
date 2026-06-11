# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.c`
- Purpose: AMDGPU GEM object lifecycle, mmap faulting, BO open/close VM attachment, major GEM ioctls, and GEM-related debugfs.
- Important symbols/config: `amdgpu_gem_object_funcs` wires free/open/close/export/mmap/vmap hooks. `amdgpu_gem_object_create()` forces `AMDGPU_GEM_CREATE_VRAM_WIPE_ON_RELEASE` and creates user BOs with the requested domains/flags.
- VM integration: `amdgpu_gem_object_open()` attaches the BO to the file’s VM, increments `bo_va` refcounts, and attaches eviction fences; `close()` detaches fences, drops VM mappings, and may clear freed page tables with a returned fence. `amdgpu_gem_va_update_vm()` sequences `amdgpu_vm_clear_freed()`, mapping updates, PDE updates, and fence merging for userspace-visible synchronization.
- IOCTL surface: visible handlers include create, userptr, mmap, wait-idle, metadata, VA map/unmap/clear/replace, GEM op queries/mutations, list-handles, and dumb-buffer create/mmap. VA ioctls validate reserved VA holes, support optional timeline syncobj output, and can delay VM updates. Metadata ioctl explicitly rejects `AMDGPU_PL_MMIO_REMAP` BOs.
- Synchronization/dependencies: uses `drm_exec` for reservation + VM PD locking, TTM VM fault helpers, HMM for userptr registration, DMA fences/syncobjs, reservation wait timeouts, and AMDGPU VM/BO helpers.
- Debugfs/study notes: `amdgpu_debugfs_gem_init()` exports `amdgpu_gem_info`, iterating all files and BO handles. Risks cluster around locking and object lifetime: open/close paths combine GEM handle semantics, VM mappings, eviction fences, import/export constraints, and compute-VM special cases.
