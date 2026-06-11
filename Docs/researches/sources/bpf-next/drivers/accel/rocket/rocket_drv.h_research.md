# Research: sources/bpf-next/drivers/accel/rocket/rocket_drv.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_drv.h`
- Purpose: shared Rocket driver-private types.
- Important symbols/configuration: `struct rocket_iommu_domain`, `struct rocket_file_priv` with per-file IOMMU domain, `drm_mm`, and scheduler entity; exported `rocket_pm_ops`.
- Integration role: connects GEM allocation and job submission to per-file virtual address management.
- Study notes: file-private mm allocator is a key design choice for userspace-visible device virtual addresses.
