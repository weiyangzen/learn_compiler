# Research: sources/bpf-next/drivers/clk/mvebu/clk-corediv.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/clk-corediv.c`
- Purpose: configurable core-divider clock driver shared across several MVEBU SoCs, mainly for NAND/core-div clocks with reload sequencing.
- Important symbols: `struct clk_corediv_desc`, `struct clk_corediv_soc_desc`, `struct clk_corediv`; SoC descriptors `armada370_corediv_soc`, `armada380_corediv_soc`, `armada375_corediv_soc`, `mv98dx3236_corediv_soc`.
- Dependencies/integration: `CLK_OF_DECLARE()` entrypoints map DT compatibles to `mvebu_corediv_clk_init()`; uses onecell provider registration.
- Risks/study notes: global static `clk_data` means only one active instance is expected; `clk_corediv_set_rate()` hardcodes a 1 ms settle delay before and after clearing reload; supported divisors are quantized to 4, 5, 6, or 8.
