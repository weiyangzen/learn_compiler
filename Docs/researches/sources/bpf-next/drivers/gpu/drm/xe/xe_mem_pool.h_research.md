# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mem_pool.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mem_pool.h`
- Purpose: public API for memory-pool creation, shadow synchronization, node allocation, and debug dumping.
- Key symbols: `xe_mem_pool_init`, `xe_mem_pool_gpu_addr`, `xe_mem_pool_bo_swap_guard`, node insert/free/address helpers.
- Dependencies/configuration: depends on `drm_mm`, `struct mutex`, and `xe_mem_pool_types.h`.
- Integration role: hides the internal pool structure while allowing clients to use suballocation and shadow-swap features.
- Risks/study notes: API shape makes caller-side locking obligations important; that is not encoded in types.
