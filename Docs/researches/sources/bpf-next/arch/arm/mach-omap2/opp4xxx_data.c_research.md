# Research: sources/bpf-next/arch/arm/mach-omap2/opp4xxx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/opp4xxx_data.c`
Purpose: OMAP4 voltage data tables for 443x and 446x MPU/IVA/CORE domains. Key symbols are the six `omap_volt_data` arrays with explicit OPP50/100/turbo/nitro voltage constants and fuse offsets. Dependencies mirror the OMAP3 file: fuse/control headers, OPP helper macros, and PM support; integration role is static voltage characterization consumed during voltage/OPP setup. Risk/study note: family differences are encoded as separate arrays, so selection logic lives elsewhere; audit that callers pick the right array for 443x vs 446x silicon.
