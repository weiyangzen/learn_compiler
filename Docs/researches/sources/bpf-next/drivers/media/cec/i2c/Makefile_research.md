# Research: sources/bpf-next/drivers/media/cec/i2c/Makefile

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/i2c/Makefile`
- Purpose: builds I2C CEC controller drivers.
- Important symbols/config: `obj-$(CONFIG_CEC_CH7322) += ch7322.o`, `obj-$(CONFIG_CEC_NXP_TDA9950) += tda9950.o`.
- Dependencies/integration: subordinate to the CEC subtree Makefile and top-level `CONFIG_CEC_CORE`.
- Risks/study notes: no special ordering beyond config gating.
