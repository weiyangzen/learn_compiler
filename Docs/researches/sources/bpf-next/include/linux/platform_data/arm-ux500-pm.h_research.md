# Research: sources/bpf-next/include/linux/platform_data/arm-ux500-pm.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/arm-ux500-pm.h`
Declares UX500 power-management hooks around PRCMU/GIC coordination and initialization. Exported functions cover IRQ pending checks, GIC decouple/recouple, CPU WFI state inspection, GIC settings copy, and `ux500_pm_init()`. This is a narrow platform integration header; risk comes from call ordering and suspend/resume assumptions, which are not encoded here.
