# Research: sources/bpf-next/drivers/bus/Kconfig

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/Kconfig`
- Purpose: top-level Kconfig menu for bus/interconnect drivers.
- Important symbols/config: declares selectable bus drivers and pulls in submenus via `source "drivers/bus/fsl-mc/Kconfig"` and `source "drivers/bus/mhi/Kconfig"`; several entries are `bool`, some `tristate`, and many encode architecture/OF/PM dependencies.
- Dependencies/integration: this file is the build-time inclusion point for the bus subtree; `CONFIG_ARM_CCI`, `CONFIG_FSL_MC_BUS`, `CONFIG_QCOM_SSC_BLOCK_BUS`, etc. control whether matching objects in `drivers/bus/Makefile` are built.
- Risks/study notes: indentation is mostly conventional, but a few entries use unusual spacing; for research, map symbols here directly to object lists in `drivers/bus/Makefile`.
