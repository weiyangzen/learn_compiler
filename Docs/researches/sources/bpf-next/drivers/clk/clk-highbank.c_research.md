# Research: sources/bpf-next/drivers/clk/clk-highbank.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-highbank.c`
- Purpose: early DT clock registration for Calxeda Highbank PLL, A9 peripheral/bus, and peripheral divider clocks.
- Key symbols: `clk_pll_*` manages lock/reset/bypass sequencing; `clk_pll_calc()` and `clk_pll_set_rate()` compute/program `DIVF/DIVQ`; `hb_clk_init()` maps the system-register block and registers one `hb_clk` per DT node.
- Integration: pure early-boot `CLK_OF_DECLARE` driver using raw MMIO and fixed parent lookup from DT.
- Risks/study notes: lock waits are unbounded busy loops; `BUG_ON(!hb_clk->reg)` makes mapping failure fatal; mapped register space is never unmapped because these are long-lived early clocks.
