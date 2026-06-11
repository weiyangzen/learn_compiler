# Research: sources/bpf-next/drivers/clk/sunxi/Makefile

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/Makefile`
Purpose: build wiring for legacy sunxi clock drivers. Important symbols/config: `obj-$(CONFIG_CLK_SUNXI)` always builds `clk-factors.o`, while `CONFIG_CLK_SUNXI_CLOCKS` and `CONFIG_CLK_SUNXI_PRCM_*` select the rest. Dependencies/integration: mirrors the Kconfig split between generic legacy factors support, normal legacy clocks, and PRCM subdrivers. Risks/study notes: this file is a useful map of which source files belong to the deprecated path versus the new `sunxi-ng` stack.
