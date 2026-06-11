# Research: sources/bpf-next/drivers/accel/rocket/rocket_gem.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_gem.h`
- Purpose: Rocket GEM object definition and ioctl declarations.
- Important symbols/configuration: `struct rocket_gem_object` extends `drm_gem_shmem_object` with file-private pointer, IOMMU domain, `drm_mm_node`, mapped size, and offset; helper `to_rocket_bo()`.
- Integration role: shared object shape for BO lifetime, mapping, and job references.
- Study notes: `offset` exists in the object but is not populated in the visible code beyond zeroing.
