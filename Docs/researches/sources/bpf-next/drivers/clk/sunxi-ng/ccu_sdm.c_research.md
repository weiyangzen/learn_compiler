# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_sdm.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_sdm.c`
Purpose: table-driven sigma-delta modulation support for exact audio-oriented PLL rates. Important symbols/config: helpers to enable/disable SDM, test supported rates, read back a rate by matching tuning pattern plus `M/N`, and retrieve required factors for a given rate. Dependencies/integration: consumed by `ccu_nm` when `CCU_FEATURE_SIGMA_DELTA_MOD` is active. Risks/study notes: the implementation intentionally does not derive general frequencies from SDM state; it only recognizes explicit table entries, reflecting the comments’ admitted lack of full hardware documentation.
