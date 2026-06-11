# Research: sources/bpf-next/drivers/clk/sunxi/clk-mod0.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-mod0.c`
Purpose: legacy support for MOD0/MMC-style clocks and their phase subclocks across multiple Allwinner SoCs. Important symbols/config: `sun4i_a10_get_mod0_factors()` computes divider fields, `sunxi_mmc_setup()` registers one main factors clock plus sample/output phase clocks, and both OF-declare and platform-driver paths exist for some compatibles. Dependencies/integration: built on the legacy factors framework; also defines separate setups for A80 and A13 MBUS. Risks/study notes: this file duplicates some concepts later generalized in `sunxi-ng` (`module divider + phase children`), and mixed early-init/platform registration means resource timing differs by instantiation path.
