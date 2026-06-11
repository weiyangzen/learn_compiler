# Research: sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/fsl-mc/vfio_fsl_mc.c`
- Purpose: VFIO group driver for fsl-mc devices, including region exposure, command-portal read/write access, IRQ ioctl plumbing, reset, mmap, and DPRC container-specific handling.
- Important symbols/config: `vfio_fsl_mc_open_device()`, `vfio_fsl_mc_reset_device()`, `vfio_fsl_mc_read/write()` enforce 64-byte portal accesses, `vfio_fsl_mc_bus_notifier()` manages driver override for devices inside a DPRC, `vfio_fsl_mc_ops` advertises physical iommufd attach helpers.
- Dependencies/integration: depends on fsl-mc APIs (`dprc_*`, `fsl_mc_obj_*`, `fsl_mc_allocate_irqs`, container scan/remove helpers) and local interrupt helpers from `vfio_fsl_mc_intr.c`.
- Risks: read/write ABI is intentionally narrow (`count == 64`, `off == 0`); DPRC devices have container-scoped side effects and notifier-driven override behavior; region `ioaddr` mappings are lazily created and cleaned per-open.
- Study notes: distinguish DPRC container devices from non-DPRC objects; much of the special logic, including reset and bus notifier usage, only applies to DPRCs.
