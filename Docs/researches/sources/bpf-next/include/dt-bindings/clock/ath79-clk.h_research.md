# Research: sources/bpf-next/include/dt-bindings/clock/ath79-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ath79-clk.h`
Purpose: minimal DT clock index list for ATH79. Important symbols: `ATH79_CLK_CPU`, `DDR`, `AHB`, `REF`, `MDIO`, and `ATH79_CLK_END`. Dependencies/integration: used by ATH79 DTS consumers and the matching clock provider to request fixed derived clocks. Risks/study notes: tiny, flat ABI with `END` as sentinel/count; any renumbering would break DTS immediately.
