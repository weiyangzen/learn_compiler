# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.c`
- Purpose: manages per-VM tiler heap contexts and dynamically allocated heap chunks used by the GPU tiler.
- Important symbols: `struct panthor_heap_pool` owns an xarray of heaps plus a kernel BO containing GPU heap-context records; `panthor_heap_create()` validates chunk geometry, allocates initial chunks, zeros a GPU context slot, and returns both heap-context VA and first-chunk VA; `panthor_heap_grow()` allocates more chunks subject to in-flight/max-chunk limits; `panthor_heap_return_chunk()` and destroy paths reclaim chunk BOs.
- Dependencies/integration: uses VM-bound kernel BOs from GEM/MMU code, GPU cache-line sizing from `gpu_info.l2_features`, and is invoked from heap-related ioctls/FW fault-handling paths.
- Risks/study notes: heap context stride must be GPU cache-line aligned; returned/grown chunk VAs encode size in low bits; grow currently uses blocking allocation and explicitly notes this is suboptimal for OOM/exception responsiveness.
