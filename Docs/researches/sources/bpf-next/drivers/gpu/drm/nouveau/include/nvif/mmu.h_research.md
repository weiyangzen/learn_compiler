# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mmu.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/mmu.h`
Runtime MMU object wrapper mirroring queried capability tables: DMA bit width, heap/type/kind counts, default memory class, per-heap sizes, per-type flags, and kind validity/type-selection helpers. It depends on `object.h`, integrates as the allocator-capability cache for `nvif_mem`/`nvif_vmm`, and risks include interpreting bitmask-based type requirements incorrectly or accepting invalid kinds.
