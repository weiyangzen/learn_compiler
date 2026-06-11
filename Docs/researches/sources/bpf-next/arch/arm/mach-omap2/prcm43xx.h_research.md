# Research: sources/bpf-next/arch/arm/mach-omap2/prcm43xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm43xx.h`
- Purpose: AM43xx PRM/CM address layout definitions: partition IDs, PRM/CM instances, clockdomain offsets, and a few key clockctrl offsets.
- Important symbols: `AM43XX_PRM_DEVICE_INST`, `AM43XX_PRM_IO_PMCTRL_OFFSET`, `AM43XX_CM_PER_EMIF_CLKCTRL_OFFSET`; these are referenced by AM43xx PRM init and suspend assembly.
- Dependencies/integration: used from `prm44xx.c` and `sleep43xx.S` to adapt the OMAP4-style PRM code to AM43xx register placement.
- Risks/study notes: this file is layout-only; correctness depends entirely on consumers pairing the right instance base with the right offset.
