# Research: sources/bpf-next/drivers/vfio/fsl-mc/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/fsl-mc/Makefile`
- Purpose: builds the fsl-mc VFIO driver from core and interrupt units.
- Important symbols/config: `vfio-fsl-mc-y := vfio_fsl_mc.o vfio_fsl_mc_intr.o`.
- Dependencies/integration: both files always build together when `CONFIG_VFIO_FSL_MC` is on.
- Risks: none in logic.
- Study notes: useful to know interrupt handling is not optional here.
