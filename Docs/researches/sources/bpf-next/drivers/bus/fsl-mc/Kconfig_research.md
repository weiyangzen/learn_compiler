# Research: sources/bpf-next/drivers/bus/fsl-mc/Kconfig

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/Kconfig`
- Purpose: Kconfig menu for the Freescale/NXP Management Complex bus and optional userspace interface.
- Important symbols/config: `FSL_MC_BUS` enables the core bus infrastructure; `FSL_MC_UAPI_SUPPORT` adds userspace management support and depends on the bus.
- Dependencies/integration: selected from the parent `drivers/bus/Kconfig`; `GENERIC_MSI_IRQ` is selected for the bus, reflecting its interrupt model.
- Risks/study notes: small but important for understanding why the subtree pulls in MSI and why UAPI support is separately gated.
