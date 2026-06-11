# Research: sources/bpf-next/drivers/bus/fsl-mc/Makefile

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/Makefile`
- Purpose: build composition for the fsl-mc subsystem.
- Important symbols/config: `mc-bus-driver-objs` lists the objects folded into `mc-bus-driver.o`; `fsl-mc-uapi.o` is only added when `CONFIG_FSL_MC_UAPI_SUPPORT` is enabled.
- Dependencies/integration: mirrors `fsl-mc/Kconfig`; the ordering is meaningful for reading subsystem structure: bus core, sys/io, object APIs, allocator, MSI, and DPRC management.
- Risks/study notes: helpful map for the visible subset; several referenced source files are not in the prompt, so treat this as linkage context only.
