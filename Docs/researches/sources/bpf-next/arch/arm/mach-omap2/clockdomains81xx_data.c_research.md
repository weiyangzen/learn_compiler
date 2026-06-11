# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains81xx_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains81xx_data.c`
TI81xx clockdomain tables for TI814x/TI816x, using the AM33xx backend and simple `cm_inst`/`clkdm_offs` mapping. The unusual part is structural: despite the `.c` suffix, the file is wrapped in a header guard, so it behaves like a guarded translation unit and documents 814x/816x capability differences in comments. Risk: `TI81XX_CM_ETHERNET_CLKDM` and `TI81XX_CM_ALWON_L3_MED_CLKDM` share the same offset, and the backend/flags comments already suggest partial hardware uncertainty.
