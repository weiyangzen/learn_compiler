# Research: sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_private.h

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_private.h`
- Purpose: private state definitions and region offset macros for the fsl-mc VFIO driver.
- Important symbols/config: `VFIO_FSL_MC_OFFSET_SHIFT/MASK`, `VFIO_FSL_MC_OFFSET_TO_INDEX`, `struct vfio_fsl_mc_irq`, `struct vfio_fsl_mc_region`, `struct vfio_fsl_mc_device`.
- Dependencies/integration: shared between the main and interrupt source files.
- Risks: offset encoding is part of userspace-visible region access semantics.
- Study notes: the region structure includes cached `ioaddr`, explaining why the main file can lazily `ioremap()` regions for portal access.
