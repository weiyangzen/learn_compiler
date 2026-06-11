# Research: sources/bpf-next/arch/arm/mach-omap2/cm1_7xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm1_7xx.h`
DRA7xx CM1/`CM_CORE_AON` addressing macros, including the richer accelerator instance list (`DSP1/2`, `EVE1-4`, `IPU`, `RTC`, `VPE`). These constants are the source of truth for DRA7xx AON clockdomain register placement. Study note: `IPU` exposes both `IPU1_CDOFFS` and `IPU_CDOFFS`, which mirrors the separate `ipu1_clkdm` and `ipu_clkdm` objects in the data table.
