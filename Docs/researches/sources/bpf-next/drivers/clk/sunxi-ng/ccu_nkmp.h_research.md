# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkmp.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkmp.h`
Purpose: descriptor/macros for N-K-M-P clocks. Important symbols/config: `struct ccu_nkmp`, `max_rate`, fixed post-divider support, and `SUNXI_CCU_NKMP_WITH_GATE_LOCK`. Dependencies/integration: macro is heavily used for PLL definitions in SoC drivers. Risks/study notes: only one canned macro is provided, so unusual PLL semantics are often modeled by hand-writing the struct in the `.c` file instead.
