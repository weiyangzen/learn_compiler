# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_div.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_div.c`
Purpose: generic divider clock ops with optional gate, mux, predivider, fixed post-divider, and update-bit support. Important symbols/config: `ccu_div_recalc_rate()`, `ccu_div_determine_rate()`, `ccu_div_set_rate()`, and parent helpers delegating to `ccu_mux_helper_*`. Dependencies/integration: relies on Linux divider helpers plus `ccu_gate` and `ccu_mux`; used by many `SUNXI_CCU_M*`/`DIV_TABLE` macros. Risks/study notes: requested rates are always rounded through divider helpers, fixed post-dividers are compensated in both determine/set/recalc paths, and update-bit hardware requires write-side bit injection before the register commit.
