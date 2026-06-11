# Research: sources/bpf-next/arch/arm/mach-omap1/tc.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/tc.h`
Purpose: register map and helper macros for the OMAP Traffic Controller and EMIFS/EMIFF windows. Important symbols: `TCMIF_BASE`, `OMAP_TC_*_PRIOR`, `EMIFS_CONFIG`, `EMIFF_SDRAM_CONFIG`, chip-select physical regions, `EMIFS_CCS(n)`, `EMIFS_ACS(n)`. Dependencies/integration: used by DMA priority code, PM suspend assembly/C, and memory-controller setup. Risks/study notes: values are hardcoded and hardware-facing; chipselect region macros shape external memory mappings.
