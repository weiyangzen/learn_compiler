# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mp.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mp.c`
Purpose: generic M/P divider clock ops, including MMC-specific timing-mode behavior. Important symbols/config: search helpers `ccu_mp_find_best*`, normal ops `ccu_mp_ops`, and wrapped MMC ops `ccu_mp_mmc_ops` that double/halve rates when `CCU_MMC_NEW_TIMING_MODE` is active. Dependencies/integration: used by many module clocks via `SUNXI_CCU_MP*` macros; depends on gate/mux/common helpers. Risks/study notes: the generic search only prefers rates `<=` target, and MMC mode changes affect effective output without changing stored divider fields, hence `CLK_GET_RATE_NOCACHE` in the macro layer.
