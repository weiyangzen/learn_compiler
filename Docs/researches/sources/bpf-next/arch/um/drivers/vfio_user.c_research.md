# Research: sources/bpf-next/arch/um/drivers/vfio_user.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vfio_user.c`
- Purpose: user-space VFIO helper layer. It opens `/dev/vfio/*`, configures the container/IOMMU, discovers device groups, sets up regions/IRQs, and performs region reads/writes via `pread`/`pwrite`.
- Important symbols: `uml_vfio_user_open_container()`, `uml_vfio_user_setup_iommu()`, `uml_vfio_user_get_group_id()`, `uml_vfio_user_setup_device()`, `vfio_set_irqs()`, and region/config/BAR read-write helpers.
- Dependencies/integration: depends on host VFIO ioctls (`VFIO_*`), UML physical-memory layout from `as-layout.h`, and is consumed directly by `vfio_kern.c`.
- Risks/study notes: DMA mapping intentionally skips the reserved binary-backed prefix of UML RAM; region read/write helpers only test `< 0`, not short I/O; group discovery assumes the sysfs `iommu_group` symlink basename is a decimal group id.
