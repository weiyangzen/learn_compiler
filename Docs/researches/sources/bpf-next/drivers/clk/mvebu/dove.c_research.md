# Research: sources/bpf-next/drivers/clk/mvebu/dove.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/dove.c`
- Purpose: Dove SoC top-level clock setup for SAR-derived core clocks, the separate divider block, and gating clocks.
- Important symbols: SAR decoding for CPU, TCLK, L2, and DDR ratios; `dove_coreclks` descriptor; gating descriptors covering USB, SATA, PCIe, SDIO, NAND, audio, crypto, etc.
- Dependencies/integration: uses `mvebu_coreclk_setup()`, optionally `dove_divider_clk_init()` for `"marvell,dove-divider-clock"`, and `mvebu_clk_gating_setup()` for `"marvell,dove-gating-clock"`.
- Risks/study notes: several frequency tables contain reserved zero entries; the divider block is a separate provider and must exist for clocks like `axi/gpu/vmeta/lcd` that are not part of the basic core-clock provider.
