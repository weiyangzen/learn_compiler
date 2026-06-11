# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mmu.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mmu.h`
Kernel MMU/VMM core. `struct nvkm_vma` tracks allocation, mapping, sparse, page-type, busy/mapped, compression-tag, and memory-reference state; `struct nvkm_vmm` manages free/root trees, managed regions, page tables, join lists, engine refs, replay, and optional RM/GSP objects; `struct nvkm_mmu` describes heap/type capabilities and owns global VMM/invalidations. Integration role is core virtual-address management below NVIF `vmm.h`. Risks are extensive: allocation/tree invariants, page-table reference counts, sparse semantics, and cross-engine invalidation.
