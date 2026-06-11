# Research: sources/bpf-next/drivers/irqchip/irq-gic-v3-its-fsl-mc-msi.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v3-its-fsl-mc-msi.c`
- Purpose: creates an MSI domain for NXP/Freescale Management Complex (fsl-mc) devices on top of an existing GIC ITS domain.
- Important symbols: `its_msi_irq_chip`, `its_fsl_mc_msi_prepare()`, and static `its_fsl_mc_msi_domain_info`.
- MSI prepare logic: only DPRC objects are valid; the code derives an ITS DeviceID from the MC device ICID using OF `of_msi_xlate()` or ACPI IORT, stores it in `info->scratchpad[0]`, and requests at least 32 power-of-two vectors from the parent ITS domain.
- Integration: `its_fsl_mc_msi_init_one()` locates an existing ITS nexus domain for a fwnode and creates an fsl-mc MSI domain over it. Early init scans both OF ITS nodes and ACPI MADT ITS entries.
- Dependencies: uses fsl-mc bus helpers, MSI core, OF/ACPI ITS discovery, and assumes the parent ITS domain already exposes MSI domain info.
- Risks/study notes: initialization is best-effort and logs rather than aborting global boot; only DPRC devices are accepted, so other MC object types cannot source MSIs through this path.
