# Research: sources/bpf-next/arch/arm/mach-omap2/cm2_7xx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2_7xx.h`
DRA7xx `CM_CORE` base/instance/register-offset macros for non-AON domains such as `L3INIT`, `GPU`, `L4PER`, and `ATL`. It is the addressing layer behind `clockdomains7xx_data.c`. Risk/study note: some offsets are sparse or non-round (`0x01fc`, `0x0520`), reinforcing that these values come from hardware layout rather than software-friendly grouping.
