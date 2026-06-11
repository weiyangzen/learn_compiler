# Research: sources/bpf-next/arch/um/drivers/vfio_user.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vfio_user.h`
- Purpose: exported data structure and API for the VFIO helper layer.
- Important symbols: `struct uml_vfio_user_device` with device FD, region table, `irqfd[]`, and all setup/teardown/config/BAR helper prototypes.
- Dependencies/integration: included by the kernel-side VFIO driver.
- Risks/study notes: region and IRQ arrays are heap-managed sidecars; callers own lifetime discipline around partial initialization.
