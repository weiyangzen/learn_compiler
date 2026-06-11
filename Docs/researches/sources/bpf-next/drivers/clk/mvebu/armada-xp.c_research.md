# Research: sources/bpf-next/drivers/clk/mvebu/armada-xp.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-xp.c`
- Purpose: Armada XP core-clock and gating-clock setup from 64-bit SAR information split across two registers.
- Important symbols: noncontiguous CPU/fabric frequency select bits across `SARL` and `SARH`; ratio tables for NBCLK/HCLK/DRAMCLK.
- Dependencies/integration: `mvebu_coreclk_setup()` plus optional gating node `"marvell,armada-xp-gating-clock"`.
- Risks/study notes: combines bitfields manually with shift constants, so off-by-one errors would be hard to spot; many ratio table entries are placeholders.
