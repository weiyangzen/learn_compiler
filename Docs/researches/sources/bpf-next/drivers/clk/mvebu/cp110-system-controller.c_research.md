# Research: sources/bpf-next/drivers/clk/mvebu/cp110-system-controller.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/cp110-system-controller.c`
- Purpose: CP110 system-controller clock provider exposing six core clocks plus up to 32 gateable peripheral clocks through a two-argument OF clock spec (`type`, `index`).
- Important symbols: `cp110_of_clk_get()` custom provider translation; fixed core clock tree rooted at 1 GHz `pll0`; custom `cp110_gate_clk` with regmap-based enable/disable; `gate_base_names[]` and `gate_flags()` encode per-gate naming and policy.
- Dependencies/integration: DT compatibles `"marvell,cp110-system-controller0"` legacy and `"marvell,cp110-clock"` current; uses `ap_cp_unique_name()` to allow multiple CP instances.
- Risks/study notes: NAND core clock parent depends on `CP110_NAND_FLASH_CLK_CTRL_REG`; gate array covers only named/non-null entries, leaving some of the 32 possible slots absent; provider consumers must pass the custom two-cell spec correctly.
