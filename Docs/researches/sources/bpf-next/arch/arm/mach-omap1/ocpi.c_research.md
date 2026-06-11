# Research: sources/bpf-next/arch/arm/mach-omap1/ocpi.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/ocpi.c`
Purpose: minimal OMAP16xx OCPI bridge enablement, mainly for USB OHCI access. Important symbols: `ocpi_enable()`, module init/exit, `ocpi_ck`, `OCPI_PROT`, `OCPI_SEC`. Dependencies/integration: depends on CPU check, clock `l3_ocpi_ck`, and exported `ocpi_enable()` referenced by USB setup. Risks/study notes: enable path clears low protection/security bits broadly rather than configuring fine-grained windows; no real disable/reset path is implemented.
