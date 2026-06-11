# Research: sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_intr.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc_intr.c`
- Purpose: interrupt allocation, eventfd trigger hookup, and cleanup for fsl-mc VFIO devices.
- Important symbols/config: `vfio_fsl_mc_irqs_allocate()`, `vfio_set_trigger()`, `vfio_fsl_mc_set_irq_trigger()`, `vfio_fsl_mc_irqs_cleanup()`.
- Dependencies/integration: uses fsl-mc IRQ pool allocation/free APIs and is invoked from the main ioctl path under `vdev->igate`.
- Risks: IRQ pool population is serialized through `vdev->vdev.dev_set->lock`; only one interrupt per IRQ index is exposed; freeing/retaining `trigger` and `name` must stay balanced.
- Study notes: unlike CDX MSI blocks, this model is one eventfd per IRQ index, count fixed to 1 in exposed VFIO IRQ info.
