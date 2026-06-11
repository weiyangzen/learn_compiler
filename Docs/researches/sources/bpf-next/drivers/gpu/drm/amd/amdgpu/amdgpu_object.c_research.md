# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.c`
- Purpose: core AMDGPU buffer-object implementation on top of DRM GEM + TTM. It creates, places, pins, maps, migrates, syncs, and destroys `struct amdgpu_bo` instances for VRAM/GTT/system/special domains.
- Important symbols: `amdgpu_bo_create*()` family handles kernel/user/VM/ISP BO creation; `amdgpu_bo_placement_from_domain()` translates GEM domains and BO flags into `ttm_place[]`; `amdgpu_bo_pin()/unpin()` enforce fixed placement and maintain `adev->{vram,gart,visible}_pin_size`; `amdgpu_bo_kmap()/kunmap()` provide CPU mappings; `amdgpu_bo_gpu_offset*()` compute GPU-visible addresses.
- Configuration/flags: many behaviors are flag-driven, especially `AMDGPU_GEM_CREATE_CPU_ACCESS_REQUIRED`, `NO_CPU_ACCESS`, `VRAM_CONTIGUOUS`, `PREEMPTIBLE`, `VRAM_WIPE_ON_RELEASE`, `VRAM_CLEARED`, `CPU_GTT_USWC`. Domain handling includes VRAM/GTT/CPU/GDS/GWS/OA/DOORBELL and special fallback logic.
- Dependencies: heavily coupled to TTM (`ttm_bo_init_reserved`, `ttm_bo_validate`, `ttm_resource_manager`), DRM GEM/PRIME/dma-buf, AMDGPU VM (`amdgpu_vm_bo_move`), KFD, VRAM manager, sync/fence code, and architecture WC support.
- Integration role: this is the memory-management glue used by user GEM ioctls, internal kernel allocations, ISP import paths, GPUVM bookkeeping, fdinfo/debugfs accounting, and release-time security wiping.
- Risks: reservation and pinning rules are strict; many helpers assume caller holds reservation or pin state. `amdgpu_bo_gpu_offset()` warns on invalid states. Imported dma-bufs are constrained to GTT pinning. Release/fault paths mix migration, eviction, and fence handling, so ordering bugs would be severe.
- Study notes: follow the lifecycle `create -> reserve -> pin/map -> use -> unpin/unreserve -> unref`. Pay attention to how placement is rewritten during pinning/fault handling and how visible-VRAM versus full-VRAM accounting changes behavior.
