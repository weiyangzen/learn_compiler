# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_bo.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_bo.c`
- Purpose: GEM shmem-backed BO creation, GPU VA allocation, import, mmap-offset exposure, and wait ioctl support.
- Key symbols: `v3d_create_object`, `v3d_bo_create_finish`, `v3d_bo_create`, `v3d_prime_import_sg_table`, `v3d_create_bo_ioctl`, `v3d_mmap_bo_ioctl`, `v3d_get_bo_offset_ioctl`, `v3d_wait_bo_ioctl`.
- Dependencies/integration: uses `drm_mm` for GPU virtual address space, `v3d_mmu_insert/remove_ptes`, shmem GEM helpers, and BO statistics in `v3d_dev`.
- Risks: BOs are pinned in MMU for lifetime, so address-space pressure matters; stats and MMU node cleanup must stay consistent on all failure paths.
