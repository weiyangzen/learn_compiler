# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/pm/Makefile

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/Makefile`
- Purpose: builds the BMIPS/Broadcom STB MIPS power-management objects when `CONFIG_BMIPS_GENERIC` is enabled.
- Important symbols/config: `obj-$(CONFIG_BMIPS_GENERIC) += s2-mips.o s3-mips.o pm-mips.o`.
- Dependencies/integration: ties the C driver and both assembly suspend helpers into one feature set.
- Risks: no independent Kconfig here; object inclusion is entirely controlled elsewhere.
