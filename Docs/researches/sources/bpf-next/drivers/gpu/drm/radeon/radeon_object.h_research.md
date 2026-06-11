# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.h

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.h`
- Purpose: BO helper header exposing Radeon domain/offset helpers, reservation wrappers, BO API declarations, and suballocator helpers.
- Important symbols/configuration: inline helpers map TTM mem types to Radeon domains (`radeon_mem_type_to_domain`), reserve/unreserve BOs, compute GPU offsets/sizes/page counts/mmap offsets, and compute suballocated IB addresses (`radeon_sa_bo_gpu_addr/cpu_addr`).
- Dependencies/integration/risk notes: this is the convenience layer every BO caller uses, so its semantics matter: `radeon_bo_gpu_offset` assumes pinned or reserved BOs, `radeon_bo_reserve` normalizes `-ERESTARTSYS` handling, and the suballocator helpers assume `drm_suballoc` is backed by `struct radeon_sa_manager`.
