# Research: sources/bpf-next/drivers/phy/intel/Makefile

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/Makefile`
- Purpose: Maps Intel PHY Kconfig symbols to object files.
- Important symbols/configuration: Four `obj-$(CONFIG_...)` lines for Keem Bay eMMC/USB and LGM combo/eMMC.
- Dependencies/integration: Establishes separate compilation units for USB/eMMC/combo PHY support.
- Risks/study notes: None; standard build glue.
