# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.c`
Purpose: manages classic nouveau VMM/VMA objects for BO mappings outside the newer UVMM path. Important symbols: `nouveau_vma_new/del/find/map/unmap`, `nouveau_vmm_init/fini`. Dependencies/integration: wraps `nvif_vmm_get/put/unmap`, `nouveau_mem_map`, BO `vma_list`, and optional `svmm`. Risks/study notes: allocation policy differs for pre-mapped non-system resources vs PTES-only reservations; `refs` and list membership make VMA reuse important to understand.
